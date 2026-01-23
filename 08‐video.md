# Запись видео в MoonWalk
MoonWalk позволяет создать видео рекордер и добавлять туда кадры. Полноценный пример можно найти [ЗДЕСЬ](https://github.com/solarmoff-afk/MoonWalk/tree/main/example-video). Подсистема использует крейт video-rs, который использует ffmpeg в свою очередь через rust обвязку
> Сборка на android крайне сложная, так как необходимо самому собрать ffmpeg под android и добавить его. Это нетривиальная задача, поэтому для работы с видео нужно включить feature "video" в Cargo.toml и он рассчитан на Desktop в первую очередь

## Включение video в проект
```rust
moonwalk = { ..., features = ["video"] }
```

Вместо "..." ваш способ подключения движка

## Создание рекордера, new_video_recorder
Этот метод создаёт новый видео рекордер. Он позволяет делать снапшоты (либо получать кадры для видео иным способом, главное иметь MoonWalk текстуру) и добавлять их в видео, а потом экспортировать это видео на диск. Операция достаточно медленная из-за расходов на кодировку и сжатие. Принимает ширину видео, высоту видео, частоту кадров видео (Рекомендуется 24), путь на диске к видео, формат видео и качество видео

> Качество видео является нереализованной фичей, но его нужно указывать так как реализация есть в планах
**Внимание**: Размеры видео должны быть чётными (делиться без остатка на два), так как это требование кодировщика

```rust
#[cfg(feature = "video")]
pub fn new_video_recorder(&self, width: u32, height: u32, fps: usize, path: &str, format: VideoFormat, preset: VideoPreset) -> Result<MoonVideo, MoonWalkError> {
    // ...
}
```

## Перечисление VideoPreset (качество)
> Качество видео не реализовано, но есть в планах. Выбирайте его на будущее

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum VideoPreset {
    #[default]
    Balanced,     // Среднее (Лучший вариант по соотношению качество/вес/скорость)
    HighQuality,  // Высокое
    LowLatency,   // Низкое
}
```

## Перечисление VideoFormat (формат видео)
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum VideoFormat {
    #[default]
    Mp4, // H.264 (Cамый совместимый)
    Mov, // H.264 (Apple совместимый)
    Mkv, // H.264 (Matroska контейнер)
    
    // TODO (в разработке) 
    Gif, // Анимация (RGB, без звука)
    Raw, // Несжатое видео (RawVideo), огромный размер, но без потерь (avi)
}
```

## Методы из структуры MoonVideo
Здесь описаны методы в структуре MoonVideo экземпляр которой рекомендуется создавать через метод **mw.new_video_recorder**

### Добавление кадра в видео, add_frame
Этот метод нужен для добавления кадра в MoonVideo. Принимает экземпляр MoonWalk и id MoonWalk текстуры. Может вернуть ошибку

```rust
pub fn add_frame(&mut self, mw: &MoonWalk, texture_id: u32) -> Result<(), MoonWalkError> {
    // ...
}
```

### Завершить запись, finish
Этот метод завершает кодировку и записывает видео на диск по пути который был указан при вызове **mw.new_video_recorder**
```rust
pub fn finish(mut self) -> Result<(), MoonWalkError> {
    // ...
}
```