# Текстурирование в MoonWalk
Текстура это изображение которое хранится в MoonWalk для применения на объекты, модификации (фильтры/кисти), сохранения на диск и генерации (векторные пути). Текстуру необязательно загружать из файловой системы, её можно получить через snapshot (screenshot), генерацию векторного пути (path builder) либо создать через растровые кисти

## Загрузка текстуры из файловой системы, load_texture
Этот метод загружает текстуру из файла на диске по его пути (который передаётся первым и единственным аргументом)
> Данная функция очень медленная, не рекомендуется подгружать всё при старте программы (так как это вызовет зависание)

### Про путь к файлу
- На Windows, Linux, MacOs указывается путь в файловой системе
- На android указывается либо путь к файловой системе (Определяется по "/" в качестве первого символа) либо как имя файла в assets.

**Android примеры:**
- "test.png" - файл test.png из assets приложения
- "data/data/com.example.package/file/test.png" - файл test.png из файловой системы

```rust
pub fn load_texture(&mut self, path: &str) -> Result<u32, error::MoonWalkError> {
    // ...
}
```

Может вернуть MoonWalkError, поэтому либо обработайте Result, либо используйте .unwrap()/.expect("REASON")
**Id текстуры**: Вместо отдельного типа адрес текстуры это u32

## Использование на объекте, set_texture
Этот метод устанавливает текстуру объекту. Сюда нужно передать id объекта и id текстуры. Id текстуры можно получить через mw.load_texture

```rust
pub fn set_texture(&mut self, id: ObjectId, texture_id: u32) {
    // ...
}
```

# UV координаты
UV координаты позволяют трансформировать текстуру визуально на объекте, что позволяет не перегенировать текстуру с применением кадрирования и делать различные анимации

## Метод set_uv
Этот метод устанавливает UV координаты для текстуры на объекте. Принимает id объекта и массив из 4 f32 (x, y, ширина, высота)
```rust
pub fn set_uv(&mut self, id: ObjectId, uv: [f32; 4]) {
    // ...
}
```

# Пример загрузки и использования текстуры
```rust
use moonwalk::{MoonWalk, ObjectId};

fn load_and_apply_texture(mw: &mut MoonWalk, image_path: &str) -> Result<ObjectId, moonwalk::error::MoonWalkError> {
    // Загружаем текстуру
    let texture_id = mw.load_texture(image_path)?;
    
    // Создаем объект для текстуры
    let sprite_id = mw.new_rect();
    
    // Устанавливаем размер (можно подогнать под размер текстуры)
    mw.set_size(sprite_id, Vec2::new(200.0, 200.0));
    
    // Применяем текстуру к объекту
    mw.set_texture(sprite_id, texture_id);
    
    // Позиционируем
    mw.set_position(sprite_id, Vec2::new(100.0, 100.0));
    
    Ok(sprite_id)
}

// Использование
match load_and_apply_texture(mw, "assets/test.png") {
    Ok(sprite_id) => println!("Текстура загружена, ID объекта: {:?}", sprite_id),
    Err(e) => eprintln!("Ошибка загрузки текстуры: {:?}", e),
}
```

# Получение пикселя из текстуры, get_texture_pixel
Этот метод нужен чтобы получить цвет конкретного пикселя текстуры по физическим координатам текстуры. Принимает x и y. Не Vec2 так как не является настройкой какого либо объекта. Возвращает option для цвета пикселя текстуры по физическим координатам в Vec4 из glam и в диапазоне от 0.0 до 1.0 (для единообразия api). Если координаты выходят за размер текстуры то возвращает None. 

> Эта операция медленная, не рекомендуется использовать каждый кадр
```rust
pub fn get_texture_pixel(&self, texture_id: u32, x: u32, y: u32) -> Option<glam::Vec4> {
    // ...
}
```

# Получение размера текстуры, get_texture_size
Возвращает размер текстуры в физических пикселях (ширина и высота), а если текстура не найдена то возвращает нули Vec2 [0.0, 0.0]
```rust
pub fn get_texture_size(&self, texture_id: u32) -> glam::Vec2 {
    // ...
}
```rust

# Примеры использования get_texture_pixel и get_texture_size
```rust
// Загружаем текстуру
let texture_id = mw.load_texture("assets/image.png").unwrap();

// Получаем размер текстуры
let texture_size = mw.get_texture_size(texture_id);
println!("Размер текстуры: {}x{}", texture_size.x, texture_size.y);

// Получаем цвет центрального пикселя
let center_x = (texture_size.x as u32) / 2;
let center_y = (texture_size.y as u32) / 2;

if let Some(pixel_color) = mw.get_texture_pixel(texture_id, center_x, center_y) {
    println!("Центральный пиксель: R={}, G={}, B={}, A={}",
        pixel_color.x, pixel_color.y, pixel_color.z, pixel_color.w);
}

// Проверка нажатия по непрозрачной части текстуры
fn is_click_on_texture(mw: &MoonWalk, texture_id: u32, click_x: u32, click_y: u32) -> bool {
    if let Some(pixel) = mw.get_texture_pixel(texture_id, click_x, click_y) {
        pixel.w > 0.1 // Альфа-канал больше 0.1
    } else {
        false // Клик вне текстуры
    }
}
```