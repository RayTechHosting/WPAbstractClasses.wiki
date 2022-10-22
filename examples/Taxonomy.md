# Taxonomy

```php
use RayTech\WPAbstractClasses\Taxonomies\AbstractTaxonomy;

class Tag extends AbstractTaxonomy {

    public function __construct() {
        $this
            // This will link it to the post type. Required
            ->setPostType( '<post type slug>' )
            // Determines if the taxonomy is a tag or a category. Choices are 'tag', 'category'. Required
            ->setType( 'tag' );
        // Also don't forget to call the parent constructor method.
        parent::__construct();
        //If you wish to override a specific or all labels start by creating a class.
        // It needs the post type slug and taxonomy type as arguments to fill in all the defaults labels left.
        $labels = new Labels($this->getPostType(), $this->getType());
        $labels->setAddNew(__('<label>', '<text domain>'));
        $this->setLabels($labels->toArray());
    }
}
```
