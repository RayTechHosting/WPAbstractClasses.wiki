# Post Type

This examples creates and configure the post type using all the provided methods from the abstract class.  
Refer to the documentation for a list of all the methods available to you.  
They should also be detected by the IDE for autocomplete.  

```php
use RayTech\WPAbstractClasses\PostTypes\AbstractPostType;

class PostType extends AbstractPostType {

    public function __construct() {
        // This will set the post type name to be created during the parent constructor method.
        // Therefore needs to be set before the call. Required
        $this->setPostType( '<post type slug>' );
        // Always call parent constructor after setting post type and before overriding defaults.
        parent::__construct();
        // Default is ['title', 'editor', 'thumbnail'] so in this example we wanted to get rid of the editor to leave place to the metaboxes.
        $this->setSupports( ['title', 'thumbnail'] );
        //If you wish to override a specific or all labels start by creating a class.
        // It needs the post type slug as an argument to fill in all the defaults labels left.
        $labels = new Labels($this->getPostType());
        $labels->setAddNew(__('<label>', '<text domain>'));
        $this->setLabels($labels->toArray());
    }
}
```
