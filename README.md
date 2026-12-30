# PHP GIF Creator

Create an animated GIF from a sequence of images with PHP and GD.

## Requirements

- PHP 8.1 or later
- GD extension with GIF encoding support

## Installation

```sh
composer require ngatngay/php-gif-creator
```

If you used the previous package, replace `ngatngay/gif-creator` in your Composer requirements. Change imports from `NgatNgay\GifCreator` or `Nightmare\GifCreator` to `LinhLung\GifCreator`.

## Usage

```php
<?php

use LinhLung\GifCreator;

require __DIR__ . '/vendor/autoload.php';

$frames = [
    'image1.png',
    'image2.png',
    'image3.png',
];

$durations = [40, 80, 40];

$creator = new GifCreator();
$gif = $creator->create($frames, $durations, 0);

file_put_contents('animated.gif', $gif);
```

Call `$creator->reset()` before using the same instance to create another GIF.

## Supported inputs

Pass frames in playback order. You can mix these inputs in one array.

- A `GdImage` object, such as the result of `imagecreatefrompng()`
- A local image path
- A trusted image URL when PHP allows remote file access
- Raw image bytes

The first frame determines the GIF dimensions and transparency. Prepare all frames at the same size and use a consistent transparent background.

## Frame durations

Supply one duration per frame in hundredths of a second. The example displays the first frame for 400 ms, the second for 800 ms and the third for 400 ms.

## Loop

The third argument to `create()` sets the GIF loop count. Pass `0` (the default) to loop indefinitely or a positive integer for a finite loop count.

## Output

Both `create()` and `getGif()` return the GIF bytes. To send the animation directly to a browser, replace the file write in the example with the following code.

```php
header('Content-Type: image/gif');
echo $creator->getGif();
```

## Credits

Based on [GifCreator](https://github.com/Sybio/GifCreator) by Clément Guillemain (Sybio). The encoder reuses parts of `GIFEncoder.class.php` by László Zsidi.

## License

The Composer metadata declares MIT. The original class header references the GNU GPL.
