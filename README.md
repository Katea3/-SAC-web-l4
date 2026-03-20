# Лабораторная работа №4: Разработка плагина для WordPress


## Ход работы

### Шаг 1. Подготовка среды

1. В локальной установке WordPress открыла папку `wp-content/plugins`.
2. Создала директорию для плагина: `usm-notes`.
3. Включила режим отладки в файле `wp-config.php`:

```php
define('WP_DEBUG', true);
```

---

### Шаг 2. Создание основного файла плагина

1. Создала файл `usm-notes.php` с метаданными плагина:

```php
<?php
/*
Plugin Name: USM Notes
Description: Плагин для создания заметок с приоритетами и датой напоминания.
Version: 1.0
Author: Ваше Имя
*/
```

2. Активировала плагин через административную панель WordPress.
3. Проверила отсутствие ошибок и успешную активацию.

---

### Шаг 3. Регистрация Custom Post Type (CPT)

1. Написала функцию регистрации пользовательского типа записи «Заметки»:

```php
function usm_register_notes_cpt() {
    $labels = array(
        'name'          => 'Заметки',
        'singular_name' => 'Заметка',
        'add_new'       => 'Добавить заметку',
        'edit_item'     => 'Редактировать заметку',
        'all_items'     => 'Все заметки',
    );

    $args = array(
        'labels'      => $labels,
        'public'      => true,
        'has_archive' => true,
        'supports'    => array('title', 'editor', 'author', 'thumbnail'),
        'menu_icon'   => 'dashicons-edit',
    );

    register_post_type('usm_notes', $args);
}
add_action('init', 'usm_register_notes_cpt');
```

2. Убедилась, что CPT отображается в административной панели и поддерживает заголовок, редактор, автора и миниатюру.
3. Проверила доступность архивной страницы `/usm_notes/`.

---

### Шаг 4. Регистрация пользовательской таксономии

1. Реализовала функцию для таксономии «Приоритет»:

```php
function usm_register_priority_taxonomy() {
    $labels = array(
        'name'          => 'Приоритеты',
        'singular_name' => 'Приоритет',
        'add_new_item'  => 'Добавить новый приоритет',
    );

    $args = array(
        'labels'       => $labels,
        'hierarchical' => true,
        'public'       => true,
    );

    register_taxonomy('priority', 'usm_notes', $args);
}
add_action('init', 'usm_register_priority_taxonomy');
```

2. Связала таксономию с CPT «Заметки».
3. Настроила таксономию как иерархическую (аналог категорий), видимую для пользователя.

---

### Шаг 5. Добавление метабокса для даты напоминания

1. Добавила метабокс через функцию `add_meta_box`:

```php
function usm_add_due_date_metabox() {
    add_meta_box(
        'usm_due_date',
        'Дата напоминания',
        'usm_due_date_callback',
        'usm_notes',
        'side',
        'default'
    );
}
add_action('add_meta_boxes', 'usm_add_due_date_metabox');

function usm_due_date_callback($post) {
    wp_nonce_field('usm_save_due_date', 'usm_due_date_nonce');
    $value = get_post_meta($post->ID, '_usm_due_date', true);
    echo '<input type="date" name="usm_due_date" value="' . esc_attr($value) . '" required />';
}

function usm_save_due_date($post_id) {
    if (!isset($_POST['usm_due_date_nonce']) ||
        !wp_verify_nonce($_POST['usm_due_date_nonce'], 'usm_save_due_date')) {
        return;
    }

    if (defined('DOING_AUTOSAVE') && DOING_AUTOSAVE) return;

    if (isset($_POST['usm_due_date'])) {
        $date = sanitize_text_field($_POST['usm_due_date']);
        if ($date < date('Y-m-d')) {
            add_filter('redirect_post_location', function($location) {
                return add_query_arg('due_date_error', 1, $location);
            });
            return;
        }
        update_post_meta($post_id, '_usm_due_date', $date);
    }
}
add_action('save_post', 'usm_save_due_date');
```

2. Сделала поле даты обязательным и добавила проверку на будущее значение.
3. Настроила отображение даты напоминания в списке заметок в административной панели.

---

### Шаг 6. Создание шорткода для отображения заметок

1. Реализовала функцию обработки шорткода `[usm_notes]`:

```php
function usm_notes_shortcode($atts) {
    $atts = shortcode_atts(array(
        'priority'    => '',
        'before_date' => ''
    ), $atts);

    $args = array(
        'post_type'      => 'usm_notes',
        'posts_per_page' => -1,
        'orderby'        => 'meta_value',
        'meta_key'       => '_usm_due_date',
        'order'          => 'ASC'
    );

    if ($atts['priority']) {
        $args['tax_query'] = array(
            array(
                'taxonomy' => 'priority',
                'field'    => 'slug',
                'terms'    => $atts['priority']
            )
        );
    }

    if ($atts['before_date']) {
        $args['meta_query'] = array(
            array(
                'key'     => '_usm_due_date',
                'value'   => $atts['before_date'],
                'compare' => '<='
            )
        );
    }

    $query = new WP_Query($args);
    if (!$query->have_posts()) return '<p>Нет заметок с заданными параметрами</p>';

    $output = '<ul class="usm-notes-list">';
    while ($query->have_posts()) {
        $query->the_post();
        $due_date      = get_post_meta(get_the_ID(), '_usm_due_date', true);
        $priority_terms = wp_get_post_terms(get_the_ID(), 'priority', array('fields' => 'names'));
        $output .= '<li><strong>' . get_the_title() . '</strong>'
                 . ' (Приоритет: ' . implode(', ', $priority_terms)
                 . ', Дата: ' . $due_date . ')</li>';
    }
    $output .= '</ul>';
    wp_reset_postdata();
    return $output;
}
add_shortcode('usm_notes', 'usm_notes_shortcode');
```

2. Реализовала обработку параметров `priority` и `before_date`.
3. Добавила вывод сообщения в случае отсутствия заметок с заданными параметрами.
4. Список заметок можно стилизовать через CSS-класс `.usm-notes-list`.

---

### Шаг 7. Тестирование плагина

1. Создала 5–6 тестовых заметок с разными приоритетами и датами напоминания.
2. Присвоила приоритеты: `High`, `Medium`, `Low`.
3. Создала страницу «All Notes» со следующими шорткодами:

```
[usm_notes]
[usm_notes priority="high"]
[usm_notes before_date="2025-04-30"]
```

4. Проверила корректное отображение заметок на сайте и работу фильтров.

---

## Контрольные вопросы

### 1. Чем пользовательская таксономия отличается от метаполя?

**Таксономия** используется для группировки и классификации записей по общему признаку. Например, таксономия «Приоритет» со значениями `High`, `Medium`, `Low` позволяет фильтровать и группировать заметки. Один термин таксономии может быть присвоен множеству записей.

**Метаполе** хранит индивидуальные данные, уникальные для конкретной записи. Например, поле `_usm_due_date` содержит дату напоминания, которая своя у каждой заметки и не предназначена для группировки.

**Вывод:** если нужна классификация и фильтрация — используется таксономия; если нужно хранить произвольное значение для отдельной записи — используется метаполе.

---

### 2. Зачем нужен nonce при сохранении метаполей?

**Nonce** (Number Used Once) — одноразовый токен безопасности, защищающий форму от CSRF-атак (подделки межсайтовых запросов).

Без проверки nonce злоумышленник может сформировать поддельный POST-запрос от имени авторизованного пользователя и изменить данные в базе данных.

В данной работе используется:
- `wp_nonce_field()` — для генерации скрытого поля с токеном при отображении формы;
- `wp_verify_nonce()` — для проверки токена при сохранении записи.

---

### 3. Важные аргументы register_post_type() и register_taxonomy() для UX

| Аргумент | Описание |
|---|---|
| `public` | Делает записи и таксономии доступными на фронтенде сайта |
| `labels` | Обеспечивает понятные названия в административной панели |
| `supports` | Определяет доступные элементы редактора: заголовок, текст, миниатюра, автор |
| `hierarchical` | Включает иерархическую структуру таксономии (удобно для приоритетов) |
| `has_archive` | Создаёт архивную страницу для CPT по URL `/usm_notes/` |
| `menu_icon` | Задаёт значок в меню административной панели |
| `rewrite` | Настраивает человекочитаемые URL (ЧПУ) для записей и архивов |
