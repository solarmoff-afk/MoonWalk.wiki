# MoonWalk bootstrap
Это лёгкий крейт (библиотека) который связывает MoonWalk и библиотеку **winit** для создания и управления окном. Он оборачивает некоторые сложности и его использование является хорошей практикой. Крейт не имеет богатого api поэтому нему просвещена только одна страница документации. Использование этого крейта не является обязательным для работы с MoonWalk, но он сильно упрощает жизнь

# Быстрый старт
Для начала необходимо подключить 3 крейта в ваш новый (либо старый) rust проект.
- moonwalk для получения экземпляра одноименной структуры MoonWalk и ObjectId (ключ для доступа к MoonWalk объекту через публичные методы api)
- moonwalk_bootstrap с Application для трейта приложения, WindowSettings для настроек окна (На android формально нет окон, но настройки также необходимы) и Runner для запуска приложения
- glam с двумерным и четырехмерным вектором (Vec2 и Vec4) для тестового использования MoonWalk

## Подключение общих крейтов
```rust
use moonwalk::{MoonWalk, ObjectId};
use moonwalk_bootstrap::{Application, Runner, WindowSettings};
use glam::{Vec2, Vec4};
```

## Дополнительное подключение для android
```rust
#[cfg(target_os = "android")]
use android_activity::AndroidApp;
```

## Реализация трейта Application
Для начала мы создадим структуру всего нашего приложения в которой будем хранить общие данные. Так как это учебный пример мы будем писать всё в main.rs, но рекомендуется разбивать проекты на несколько модулей. Название структуры будет **ExampleApp**, вы можете использовать своё название

```rust
struct ExampleApp {
    sprite_id: Option<ObjectId>,
}

impl TextureApp {
    fn new() -> Self {
        Self {
            sprite_id: None,
        }
    }
}
```

После объявления главной структуры необходимо реализовать для неё трейт Application из moonwalk_bootstrap
```rust
impl Application for TextureApp {

}
```

### Метод on_start
Данный метод вызывается как только MoonWalk и winit готовы к работе. В качестве получаемых аргументов имеет:
- **&mut self**
- **mw: &mut MoonWalk** - Экземпляр основной структуры движка
- **viewport: Vec2** - **Физические** размеры окна. X это ширина, Y это высота

### Метод on_update
Вызывается стабильно каждый кадр. Можно использовать для обновления параметров и так далее. Аргументы:
- **&mut self**
- **dt: f32** - deltatime (статическое значение с плавающей точкой, которое возвращает длительность в секундах между последним кадром и текущим)

### Метод on_draw
Вызывается каждый кадр как и **on_update**, но в отличии от on_update имеет среди аргументов экземпляр структуры MoonWalk. **on_update** можно используется для обновлений не связанных с рендером, а **on_draw** для связанных. Аргументы:
- **&mut self**
- **mw: &mut MoonWalk** - Экземпляр основной структуры движка

### Метод on_resize
Вызывается при изменении размеров окна. Вызов невозможен на android. Аргументы:
- **&mut self**
- **mw: &mut MoonWalk** - Экземпляр основной структуры движка
- **viewport: Vec2** - **Физические** размеры окна. X это ширина, Y это высота

### Метод on_pre_render
Вызывается перед рендером, может вернуть цвет для очистки экрана (опционально). Аргументы:
- **&mut self**

### Метод on_touch
Вызывается при нажатии пальцем/мышкой по окну. Используются координаты относительно окна, а не оконного менеджера. Аргументы:
- **&mut self**
- **mw: &mut MoonWalk** - Экземпляр основной структуры движка
- **phase: TouchPhase** - Событие из перечисления TouchPhase
- **position: Vec2** - Физическая позиция клика

#### Перечисление TouchPhase
Оно используется для передачи события в функцию
```rust
#[derive(Debug, Clone, Copy, PartialEq)]
pub enum TouchPhase {
    Started,     // Начало нажатия
    Moved,       // Перемещение
    Ended,       // Отпускание (release)
    Cancelled,   // Отмена
}
```

### Метод on_exit
Вызывается при закрытии окна. Аргументы:
- &mut self

## Main функция
В точке входа нужно заполнить WindowSettings и запустить приложение

### Структура WindowSettings
```rust
#[derive(Debug, Clone)]
pub struct WindowSettings {
    pub title: String,
    pub min_size: Option<Vec2>,
    pub max_size: Option<Vec2>,
    pub initial_size: Vec2,
    pub resizable: bool,
    pub transparent: bool,
    pub decorated: bool,
    pub clear_color: Option<Vec4>,
}
```

Вы можете заполнить каждый параметр отдельно, либо использовать метод ::new() для быстрого старта

```rust
let settings = WindowSettings::new("MoonWalk example app", 800.0, 600.0).resizable(true);
```