# Metabox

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
