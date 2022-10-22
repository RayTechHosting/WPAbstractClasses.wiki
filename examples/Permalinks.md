# Permalinks

```php
use RayTech\WPAbstractClasses\Permalinks\AbstractPermalink;

class Permalinks extends AbstractPermalink {

    public function __construct() {
        // This will set the post type to link to. Required
        $this->setPostType( '<post type slug>' );
        // Parent constructor always needs to be called.
        parent::__construct();
    }
}
```
