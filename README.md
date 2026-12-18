<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-immutable-fs-trees">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# php-immutable-fs-trees

[![CI](https://github.com/hexlet-components/php-immutable-fs-trees/actions/workflows/phpci.yaml/badge.svg)](https://github.com/hexlet-components/php-immutable-fs-trees/actions/workflows/phpci.yaml)
[![Check](https://github.com/hexlet-components/php-immutable-fs-trees/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/php-immutable-fs-trees/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-immutable-fs-trees), образовательного проекта.

Functions for working with trees.

## Examples

```php
<?php

use function Php\Immutable\Fs\Trees\trees\mkdir;
use function Php\Immutable\Fs\Trees\trees\mkfile;
use function Php\Immutable\Fs\Trees\trees\getName;
use function Php\Immutable\Fs\Trees\trees\isDirectory;
use function Php\Immutable\Fs\Trees\trees\isFile;
use function Php\Immutable\Fs\Trees\trees\map;

isFile(mkfile('config')); // true
isDirectory(mkdir('etc')); // true

$tree = mkdir('etc', [mkfile('config'), mkfile('hosts')]);

map(fn($node) => array_merge($node, ['name' => strtoupper(getName($node))]), $tree);
// [
//    name => 'ETC',
//    children => [
//        [ name => 'CONFIG', meta => [], type => 'file' ],
//        [ name => 'HOSTS', meta => [], type => 'file' ]
//    ],
//    meta => [],
//    type => 'directory'
// ]
```
