Modul event adalah module yang menyediakan service `event`, yang bertugas memanggil suatu fungsi ketika suatu kejadian terjadi. Ini adalah salah satu cara yang paling general untuk memberitahukan modul/fungsi/job lain ketika suatu hal yang mereka butuhkan sedang terjadi.

Semua event harus didaftarkan di konfigurasi aplikasi, atau konfigurasi modul dengan nama `events`. Contoh konfigurasi event bisa dilihat di bawah:

```php
<?php

return [
    'name' => 'Phun',
    ...
    'events' => [
        'post:created' => [
            'post' => 'Core\\Event\\Post::created'
        ]
    ]
]
```

Berdasarkan konfigurasi di atas, teks `post:created` adalah nama event. Teks `post` adalah nama modul yang mendaftarkannya, satu modul hanya bisa mendaftarkan satu event yang sama dalam satu aplikasi, jadi event `post:created` hanya bisa dipanggil oleh modul `post` sekali saja, tapi modul post masih bisa mendengarkan event `post:updated`, `post:deleted` dan lain-lain. Jika ada dua event yang didaftarkan dengan nama modul yang sama, maka hanya salah satu yang akan dipanggil, tidak ada ketentuan pasti yang mana yang akan dipanggil.

`Core\\Event\\Post::created` adalah nama class dan method yang akan dipanggil ketika event yang dia dengarkan terjadi. Method yang dipanggil adalah method static.

## Contoh Event

Di bawah adalah contoh sederhana bagaimana membuat sebuah event class. File ini biasanya disimpan di `./modules/[module]/event/[Class].php` dan terdaftar di konfigurasi modul di properti `autoload->classes`.

Ini adalah contoh konfigurasi modul `core` untuk mendaftrakan event class dan event listener.

```php
<?php
// modules/core/config.php

return [
    'autoload' => [
        'classes' => [
            'Core\\Event\\Post' => 'modules/core/event/Post.php'
        ]
    ],
    'events' => [
        'post:created' => [
            'core' => 'Core\\Event\\Post::created'
        ],
        'post:updated' => [
            'core' => 'Core\\Event\\Post::updated'
        ]
    ]
];
```

Kemudian contoh file event class

```php
<?php
// modules/core/event/Post.php

namespace Core\\Event;

class Post {
    static function created($post){
        // do something with $post
    }

    static function update($post, $old){
         // do something with $post and $old post.
    }
}
```

Dan event tersebut bisa dipanggil dari kontroler dengan cara seperti di bawah:

```php
<?php
// modules/core/controller/IndexController.php

class IndexController exteds \Controller
{
    public function createAction(){
        $post = Post::created($_POST);
        $this->event->fire('post:created', $post);
    }

    public function updateAction(){
        $new_post = $_POST;
        $old_post = Post::get($id);
        $this->event->fire('post:updated', $new_post, $old_post);
    }
}
```