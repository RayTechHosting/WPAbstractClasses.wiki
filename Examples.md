# Examples

## Metabox

This will give you examples of how you can create easily a metabox for a post type of your choosing.

```php
use RayTech/WPAbtractClasses/Metaboxes/AbstractMetaBox;

class Meta extends AbstractMetaBox {

    public function __construct() {
        // The parent construct needs to always be called as it is within the parent constuctor that all the wordpress 
        // functions to register the metabox happens.
        parent::__construct();

        $this
            // Sets Post Type to link the meta box to. Defaults to post if not called. Required
            ->setPostType( '<post type slug>' )
            // Sets the metabox header.
            ->setHeader( 'Meta' )
            // Sets the slug used in html id/name.
            ->setSlug( 'meta' )
            // Sets the amount of columns to set the metabox grid.
            ->setColumns( 3 );
            /**
             * Add as many input as needed using this command.
             * 
             * $this->addInput(<type>, <label>, <html id/name>, <args/options>);
             * 
             * Field types are: checkbox, color, date, datetime, email, file, hidden, media, number, password, radio
             * range, select, telephone, text, textarea, time, url, week, wysiwyg
             */
            $this->addInput('number', __('Number', 'domain'), 'number', ['min'=> '10', 'max' => '20']);
    }
}
```

## Permalinks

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

## Post Type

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

## Taxonomy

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
