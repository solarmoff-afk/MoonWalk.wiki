# FFI биндинги

MoonWalk предоставляет C API для интеграции с другими языками программирования.

## Обзор

FFI (Foreign Function Interface) позволяет использовать MoonWalk из:
- C/C++
- Python (через ctypes)
- других языков, поддерживающих вызов C функций

## Инициализация и завершение

### moonwalk_init(window_handle, display_handle)
Инициализирует MoonWalk с дескрипторами окна.

Параметры:
- window_handle: дескриптор окна
- display_handle: дескриптор дисплея

Возвращает:
- указатель на MoonWalk или NULL при ошибке

### moonwalk_shutdown(state_ptr)
Освобождает ресурсы MoonWalk.

Параметры:
- state_ptr: указатель на MoonWalk

## Управление рендерингом

### moonwalk_set_viewport(state_ptr, width, height)
Устанавливает размер области отрисовки.

### moonwalk_render_frame(state_ptr, r, g, b, a)
Отрисовывает кадр с указанным цветом фона.

## Работа с объектами

### moonwalk_new_rect(state_ptr)
Создает новый прямоугольник.

### moonwalk_new_text(state_ptr)
Создает новый текстовый объект.

## Конфигурация объектов

### moonwalk_config_position(state_ptr, id, x, y)
Устанавливает позицию объекта.

### moonwalk_config_size(state_ptr, id, width, height)
Устанавливает размер объекта.

### moonwalk_config_rotation(state_ptr, id, angle_degrees)
Устанавливает поворот объекта.

### moonwalk_config_color(state_ptr, id, r, g, b, a)
Устанавливает цвет объекта.

### moonwalk_config_z_index(state_ptr, id, z)
Устанавливает Z-индекс объекта.

### moonwalk_config_text(state_ptr, id, text_ptr)
Устанавливает текст для текстового объекта.

## Работа со шрифтами

### moonwalk_load_font(state_ptr, path_ptr, size)
Загружает шрифт из файла.

### moonwalk_config_font(state_ptr, object_id, font_id)
Применяет шрифт к текстовому объекту.

## Дополнительные функции

### moonwalk_set_rounded(state_ptr, object_id, tl, tr, br, bl)
Устанавливает закругленные углы.

### moonwalk_delete_object(state_ptr, id)
Удаляет объект.

### moonwalk_clear_all(state_ptr)
Удаляет все объекты.

## Пример использования из C

```c
// Инициализация
MoonWalk* renderer = moonwalk_init(window_handle, display_handle);

// Создание прямоугольника
uint32_t rect_id = moonwalk_new_rect(renderer);
moonwalk_config_position(renderer, rect_id, 100.0f, 100.0f);
moonwalk_config_size(renderer, rect_id, 200.0f, 150.0f);
moonwalk_config_color(renderer, rect_id, 1.0f, 0.0f, 0.0f, 1.0f);

// Отрисовка
moonwalk_render_frame(renderer, 0.1f, 0.1f, 0.1f, 1.0f);

// Завершение
moonwalk_shutdown(renderer);
```