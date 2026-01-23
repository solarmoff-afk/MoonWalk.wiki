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

impl ExampleApp {
    fn new() -> Self {
        Self {
            sprite_id: None,
        }
    }
}
```

После объявления главной структуры необходимо реализовать для неё трейт Application из moonwalk_bootstrap
```rust
impl Application for ExampleApp {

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
    // Заголовок окна, отображаемый в верхней панели окна
    pub title: String,

    // Минимальный разрешенный размер окна (ширина и высота)
    // None минимальный размер не ограничен
    pub min_size: Option<Vec2>,

    // Максимальный разрешенный размер окна (ширина и высота)
    // None максимальный размер не ограничен
    pub max_size: Option<Vec2>,
    
    // Начальный размер окна при создании (ширина и высота)
    pub initial_size: Vec2,

    // Можно ли изменять размер окна (перетаскиванием границ)
    pub resizable: bool,

    // Прозрачность окна (позволяет видеть контент под окном)
    pub transparent: bool,

    // Отображать ли стандартное оформление окна (рамка, кнопки закрыть/свернуть)
    pub decorated: bool,

    // Цвет очистки экрана (фон окна) перед отрисовкой кадра
    pub clear_color: Option<Vec4>,
}
```

Вы можете заполнить каждый параметр отдельно, либо использовать метод ::new() для быстрого старта

```rust
let settings = WindowSettings::new("MoonWalk example app", 800.0, 600.0).resizable(true);
```

### Запуск
Для запуска используем структуру Runner передавая WindowSettings и нашу структуру **let app = ExampleApp::new();**

```rust
Runner::run(app, settings)
```

### Итоговая функция main
```rust
#[cfg(not(target_os = "android"))]
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let app = ExampleApp::new();
    let settings = WindowSettings::new("MoonWalk example app", 800.0, 600.0).resizable(true);
    Runner::run(app, settings)
}
```

# Полный пример (ExampleApp)
```rust
use moonwalk::{MoonWalk, ObjectId};
use moonwalk_bootstrap::{Application, Runner, WindowSettings};
use glam::{Vec2, Vec4};

#[cfg(target_os = "android")]
use android_activity::AndroidApp;

struct ExampleApp {
    sprite_id: Option<ObjectId>,
}

impl ExampleApp {
    fn new() -> Self {
        Self {
            sprite_id: None,
        }
    }
}

impl Application for ExampleApp {
    fn on_start(&mut self, mw: &mut MoonWalk, viewport: Vec2) {
        
    }

    fn on_update(&mut self, dt: f32) {

    }

    fn on_draw(&mut self, mw: &mut MoonWalk) {
        
    }

    fn on_resize(&mut self, mw: &mut MoonWalk, viewport: Vec2) {
        
    }

    // on_touch, on_pre_render и on_exit пропущены
}

#[cfg(not(target_os = "android"))]
fn main() -> Result<(), Box<dyn std::error::Error>> {
    let app = ExampleApp::new();
    let settings = WindowSettings::new("MoonWalk example", 800.0, 600.0).resizable(true);
    Runner::run(app, settings)
}

#[cfg(target_os = "android")]
#[unsafe(no_mangle)]
fn android_main(app: AndroidApp) {
    android_logger::init_once(
        android_logger::Config::default().with_max_level(log::LevelFilter::Info)
    );

    // Для logcat
    log::info!("MoonWalk: android_main started");

    let stress_app = ExampleApp::new();
    let settings = WindowSettings::new("MoonWalk example", 0.0, 0.0);
    Runner::run(stress_app, settings, app).unwrap();
}

#[cfg(target_os = "android")]
fn main() {}
```