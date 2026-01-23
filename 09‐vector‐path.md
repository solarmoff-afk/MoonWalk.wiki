# Векторные пути в MoonWalk
PathBuilder предоставляет api для создания векторных путей с последующим рендерингом в текстуру MoonWalk. Использует библиотеку **lyon** для тесселяции векторных путей

## new_path_builder
Метод new_path_builder создаёт сборщик пути, не принимает аргументы, возвращает PathBuilder

```rust
pub fn new_path_builder(&self) -> PathBuilder {
    // ...
}
``` 

# PathBuilder
## Перемещение к начальной точке, pb.move_to
Начинает новый подпуть с указанной точки

```rust
pb.move_to(x, y);
```

## Линия, pb.line_to
Добавляет прямую линию от текущей точки к указанной

```rust
builder.line_to(x, y);
```

## Квадратичная кривая Безье, pb.quadratic_bezier_to
Добавляет квадратичную кривую Безье
- **cx, cy:** контрольная точка
- **x, y:** конечная точка

```rust
builder.quadratic_bezier_to(cx, cy, x, y);
```

## Кубическая кривая Безье, pb.cubic_bezier_to
Добавляет кубическую кривую Безье
- **ctrl1_x, ctrl1_y:** первая контрольная точка
- **ctrl2_x, ctrl2_y:** вторая контрольная точка
- **x, y** конечная точка

```rust
builder.cubic_bezier_to(ctrl1_x, ctrl1_y, ctrl2_x, ctrl2_y, x, y);
```

## Замыкание пути, pb.close()
Замыкает текущий подпуть, соединяя конечную точку с начальной прямой линией

```rust
builder.close();
```

## Цвет, pb.set_color
Устанавливает цвет заливки или обводки пути

```rust
builder.set_color(glam::Vec4::new(r, g, b, a));
```

## Обводка, pb.set_stroke
Включает режим обводки с указанной толщиной в пикселях

```rust
builder.set_stroke(width);
```

## Концы линий, pb.set_line_cap
Для начала необходимо подключить перечисление

```rust
use moonwalk::path::LineCap;
```

И теперь можно установить тип концов линий
```rust
builder.set_line_cap(LineCap::Butt);   // Обрубленный конец
builder.set_line_cap(LineCap::Round);  // Скругленный конец
builder.set_line_cap(LineCap::Square); // Квадратный выступ
```

## Соединения линий, pb.set_line_join
Для начала необходимо подключить перечисление

```rust
use moonwalk::path::LineJoin;
```

И теперь можно установить тип соединения линий
```rust
builder.set_line_join(LineJoin::Miter); // Острый угол
builder.set_line_join(LineJoin::Round); // Скругленный угол  
builder.set_line_join(LineJoin::Bevel); // Срезанный угол (фаска)
```

## Правило заливки, pb.set_fill_rule
Для начала необходимо подключить перечисление

```rust
use moonwalk::path::FillRule;
```

И теперь можно установить правило заливки
```rust
builder.set_fill_rule(FillRule::NonZero); // Стандартное правило SVG
builder.set_fill_rule(FillRule::EvenOdd); // Правило четности (для фигур с дырками)
```

## Точность тесселяции, pb.set_tolerance
Устанавливает допуск тесселяции. Меньшие значения дают более точные результаты, но требуют больше вершин

```rust
builder.set_tolerance(0.1);
```

## Рендеринг пути в новую текстуру
Создает новую текстуру указанного размера и рендерит в неё путь

```rust
let texture_id = builder.tessellate(mw, width, height);
```

- **mw**: Экземпляр структуры MoonWalk
- **width**: Ширина выходной текстуры
- **height**: Ширина выходной текстуры

### Рендеринг пути в существующую текстуру
Рендерит путь в уже существующую текстуру (перезаписывает содержимое). Полезно для трансформаций путей

```rust
builder.tessellate_to(mw, existing_texture_id, width, height);
```

- **mw**: Экземпляр структуры MoonWalk
- **existing_texture_id**: Id существующей MoonWalk текстуры
- **width**: Ширина выходной текстуры
- **height**: Ширина выходной текстуры

# Пример
```rust
fn create_simple_shape(mw: &mut MoonWalk) -> u32 {
    let mut builder = mw.new_path_builder();
    
    // Красная заливка
    builder.set_color(Vec4::new(1.0, 0.0, 0.0, 1.0));
    
    // Рисуем пятиугольник
    builder.move_to(100.0, 0.0);
    builder.line_to(169.0, 58.0);
    builder.line_to(137.0, 145.0);
    builder.line_to(63.0, 145.0);
    builder.line_to(31.0, 58.0);
    builder.close();
    
    builder.tessellate(mw, 200, 200)
}
```