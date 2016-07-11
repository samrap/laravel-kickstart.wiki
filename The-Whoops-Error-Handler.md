Laravel Kickstart requires the [`filp/whoops`](https://github.com/filp/whoops) error handler by default, however one manual step is required to utilize it.

Head over to `app/Exceptions/Handler.php` and replace:

```php
use Illuminate\Foundation\Exceptions\Handler as ExceptionHandler;
```

with:

```php
use Samrap\Kickstart\Exceptions\Handler as ExceptionHandler;
```

Now, every time an error is thrown while in debug mode, the Whoops handler will be used to provide beautiful error reporting. And not to worry, the Whoops handler will never be used in production mode. 