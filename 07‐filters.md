# Фильтры в MoonWalk
Фильтры в MoonWalk нужны для обработки уже существующей текстуры

## Блюр по гауссу, blur_texture
Этот метод перезаписывает текстуру применив к ней блюр по гауссу. Для правильного блюра обязательно применить блюр дважды, первый раз с horizontal = true (горизонтальный проход), второй раз с horizontal = false (вертикальный проход). Принимает id текстуры, радиус блюра и является ли проход горизонтальным (true/false)

```rust
pub fn blur_texture(&mut self, texture_id: u32, radius: f32, horizontal: bool) {
    // ...
}
```

## Яркость, brightness
Этот метод перезаписывает текстуру обновив её яркость. Принимает id текстуры и значение яркости. 0.0 это нулевая яркость, 1.0 это стандартная (как в оригинале), а 2.0 это в два раза ярче оригинала

```rust
pub fn brightness(&mut self, texture_id: u32, factor: f32) {
    // ...
}
```

## Контраст, contrast
Этот метод перезаписывает текстуру обновив её контраст. Принимает id текстуры и новое значение контраста

```rust
pub fn contrast(&mut self, texture_id: u32, contrast: f32) {
    // ...
}
```

## Насыщенность, saturation
Этот метод перезаписывает текстуру обновив её насыщенность. Принимает id текстуры и новое значение насыщенности

```rust
pub fn saturation(&mut self, texture_id: u32, sat: f32) {
    // ...
}
```

## Тон, hue_shift
Этот метод перезаписывает текстуру обновив её тон. Принимает id текстуры и градусы для угла поворота цветового колеса (от 0 до 360)
> Градусы, а не радианы (как для вращения объектов)

```rust
pub fn hue_shift(&mut self, texture_id: u32, degrees: f32) {
    // ...
}
```

## Матрица цвета, color_matrix
Этот метод применяет произвольную цветовую матрицу к текстуре. Это позволяет делать сложные  эффекты типа сепии, инверсии, замены каналов (rgb на bgr) и так далее

**Формула:** пиксель = матрица * пиксель + offset. Принимает texture_id, это id текстуры для трансформации, matrix (матрица 4 на 4 из glam) где:
 - Столбцы матрицы отвечают за входные каналы (R, G, B, A)
 - Строки отвечают за выходные каналы.

Также метод принимает offset (Vec4 из glam) который прибавляется к результату (смещение цвета)
```rust
pub fn color_matrix(&mut self, texture_id: u32, matrix: Mat4, offset: Vec4) {
    // ...
}
```

### Примеры матриц
```rust
// Сепия
let sepia = Mat4::from_cols_array(&[
    0.393, 0.769, 0.189, 0.0,
    0.349, 0.686, 0.168, 0.0,
    0.272, 0.534, 0.131, 0.0,
    0.0,   0.0,   0.0,   1.0,
]);

// Чёрно-белое
let grayscale = Mat4::from_cols_array(&[
    0.299, 0.587, 0.114, 0.0,
    0.299, 0.587, 0.114, 0.0,
    0.299, 0.587, 0.114, 0.0,
    0.0,   0.0,   0.0,   1.0,
]);

// Инверсия цветов
let invert = Mat4::from_cols_array(&[
    -1.0,  0.0,  0.0, 0.0,
     0.0, -1.0,  0.0, 0.0,
     0.0,  0.0, -1.0, 0.0,
     1.0,  1.0,  1.0, 1.0,
]);

// Усиление красного канала
let red_boost = Mat4::from_cols_array(&[
    1.5, 0.0, 0.0, 0.0,
    0.0, 1.0, 0.0, 0.0,
    0.0, 0.0, 1.0, 0.0,
    0.0, 0.0, 0.0, 1.0,
]);

// Смещение цвета (теплый фильтр)
let warm_filter = Mat4::from_cols_array(&[
    1.2, 0.0, 0.0, 0.0,
    0.0, 1.0, 0.0, 0.0,
    0.0, 0.0, 0.8, 0.0,
    0.0, 0.0, 0.0, 1.0,
]);
```

## Хромокей, chromakey
Этот метод позволяет использовать фильтр который применяет к текстуре хромокей, то есть заменяет указанный цвет на прозрачный. Принимает id текстуры у которой будет заменён цвет, принимает сам цвет (Vec3 из glam, не Vec4 так как прозрачность в этом контексте не учитывается) и силу применения фильтра (f32)
> Если ваш цвет Vec4 то просто передайте xyz, а w не передавайте)

```rust
pub fn chromakey(&mut self, texture_id: u32, key_color: Vec3, tolerance: f32) {
    self.renderer.apply_chromakey(texture_id, key_color.to_array(), tolerance);
}
```

# Пример использования фильтров
```rust
// Загружаем текстуру
let texture_id = mw.load_texture("photo.jpg").unwrap();

// Блюр по Гауссу (радиус 5px)
mw.blur_texture(texture_id, 5.0, true);  // Горизонтальный проход
mw.blur_texture(texture_id, 5.0, false); // Вертикальный проход

// Яркость (+50%)
mw.brightness(texture_id, 1.5);

// Контраст (увеличить на 30%)
mw.contrast(texture_id, 1.3);

// Насыщенность (уменьшить на 50%)
mw.saturation(texture_id, 0.5);

// Изменить тон на 180° (инвертировать цвета)
mw.hue_shift(texture_id, 180.0);

// Хромокей: убрать зеленый фон
let green_color = Vec3::new(0.0, 1.0, 0.0);
mw.chromakey(texture_id, green_color, 0.2);

// Цветовая матрица: сепия
let sepia_matrix = Mat4::from_cols_array(&[
    0.393, 0.769, 0.189, 0.0, // R
    0.349, 0.686, 0.168, 0.0, // G
    0.272, 0.534, 0.131, 0.0, // B
    0.0,   0.0,   0.0,   1.0, // A
]);
mw.color_matrix(texture_id, sepia_matrix, Vec4::ZERO);
```

# Маска
Фильтр маски, он позволяет взять две текстуры (одна исходная, вторая маска) у которой есть прозрачные пиксели (альфа канал) и использовать как маску для основной текстуры

## Параметр invert
- Если не инвертирована (false), то прозрачные пиксели маски делают пиксели исходной текстуры видимыми, а непрозрачные скрывает
- Если инвертирована (true) то прозрачные маски скрывают пиксель, а непрозрачные делают видимой (классическая маска)

## Метод apply_mask
Этот метод применяет маску к текстуре. Принимает id исходной текстуры, id маски (у которой будет использовать альфа канал) и bool параметр который отвечает за то, будет ли инвертирована маска.

```rust
pub fn apply_mask(&mut self, target_id: u32, mask_id: u32, invert: bool) {
    // ...
}
```

## Простой пример маски
```rust
// Загружаем основную текстуру и текстуру-маску
let main_texture = mw.load_texture("image.png").unwrap();
let mask_texture = mw.load_texture("mask.png").unwrap(); // PNG с прозрачностью

// Применяем маску
mw.apply_mask(main_texture, mask_texture, false);

// Теперь основная текстура имеет форму маски
let sprite = mw.new_rect();
mw.set_texture(sprite, main_texture);
```

## Сложный пример маски
```rust
fn on_start(&mut self, mw: &mut MoonWalk, viewport: Vec2) {
    let mars_texture_id = mw.load_texture("assets/mars.jpg").unwrap(); 
    let font = mw.load_font("assets/Hundo.ttf", "Hundo").unwrap();

    // Рендер контейнеры пока не разбирались, он тут используется для генерации текстуры в реальном времени
    // Информация про рендер контейнер будет дальше в документации
    let width = 600;
    let height = 300;
    let mut container = mw.new_render_container(width, height);
    
    let text_id = container.new_text("MARS", font, 86.0); 
    container.set_position(text_id, Vec2::new(10.0, 10.0)); 
    container.set_color(text_id, Vec4::new(1.0, 1.0, 1.0, 1.0));
    container.draw(mw, Some(Vec4::ZERO));
    
    let mask_id = container.snapshot(mw, 0, 0, width, height);
    
    // Применяем маску
    mw.apply_mask(mars_texture_id, mask_id, true);
         
    let bg = mw.new_rect();
    mw.set_size(bg, viewport);
    mw.set_color(bg, Vec4::new(0.0, 0.0, 0.0, 1.0));
        
    let result_obj = mw.new_rect();
    mw.set_position(result_obj, Vec2::new(100.0, 100.0));
    mw.set_size(result_obj, Vec2::new(width as f32, height as f32));
    mw.set_texture(result_obj, mars_texture_id);

    mw.save_texture(mars_texture_id, "assets/output.png").unwrap();
}
```

### Результат
![alt](https://github.com/solarmoff-afk/MoonWalk/blob/main/assets/mars.jpg?raw=true)
![alt](https://github.com/solarmoff-afk/MoonWalk/blob/main/assets/output.png?raw=true)