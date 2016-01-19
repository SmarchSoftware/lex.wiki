The Lex config file (<yourwebroot>\config\lex.php) is meant to give you control over which views to load and provide access to the varying parts of this package. The file itself contains some other miscellaneous options as well.

* [Access Control](#access-control)
* [Miscellaneous](#miscellaneous)
* [Views](#views)

***

### Miscellaneous
**Layout** 
Lex assumes you already have a master layout. Specify it here so that view partials that Lex uses for forms will know how to theme your app. A default is provided that is pretty common.

    'layout' => 'layouts.app',

**Section**
In your master layout, this is the name of the section that your master layout uses. Lex will use this name for it's sectional content.

*i.e. if you use yield('content') in your master layout for the position where you want Lex to appear then the section is called "content".*

	'section' => 'content',

**Title**
This is the text that shows up on the header of the index page.

	'title' => 'Lex Currency',

**Pagination**
By default, Lex uses a pagination of "15". You can modify that  by changing the value in this configuration section.

	'pagination' => '15',

***

### Access Control

Lex comes ready to go with pre-defined permissions to access all the different areas. By default it is disabled, but once you are ready to use authorization in your app, you can switch it to enabled by changing the value of **"*enable*"** from **false** to **true**. 

Currently, there are 3 types of authorization **driver** options to choose from, pick the appropriate one for your usage needs :

 - *Laravel (default)*
	 - if you are using laravel's default "Auth" / "Gate" methods, choose "laravel" as your driver.
 - *Sentinel*
	 - if you are using the popular Cartalyst\Sentinel package, choose "sentinel" as your driver.
 - *Shinobi*
	 	- if you are using the popular Caffeinated\Shinobi package, choose "shinobi" as your driver.

The next five acl options (index, create, show, edit, destory) will related to your permissions in your app. Some sensible defaults are provided but feel free to change these however you see fit.

     /*
     |-------------------------------------------------------------------------
     | Authorization ?
     |-------------------------------------------------------------------------
     |
     | Out of the box, Lex can optionally use Laravel's built in authorization
     | methods. If you wish to make use of them, switch the enable param
     | to true and then use the permissions that your app requires.
     |
     | Note : Lex itself  does not provide authorization and when/if you
     | decide to enable the ACL options, the Auth::user() methods "can"
     | "can" and "cannot" must already have those permissions defined.
     | Installing/enabling authorization is outside Lex's scope.
     |
     | ACL overview :
     | 'enable' true/false
     | 'driver' [ "laravel" or "shinobi" or "sentinel" ]
     | 'index' is to view the index page.
     | 'create' is to create new currencies.
     | 'show' is to view individual currencies.
     | 'edit' is to change existing currencies.
     | 'destroy' is to delete existing currencies.
     |
     */  
    'acl' => [
         'enable'    => false,
         'driver'    => 'laravel',
         'index'     => 'lex.index',            
         'create'    => 'lex.create',
         'show'      => 'lex.show',
         'edit'      => 'lex.edit',
         'destroy'   => 'lex.destroy'       
     ],


***

### Views

Much like the [Access Control](#access-control), the views that Lex uses can be controlled from the config file. So if you already have your own view partials that you want to use, simply tell Lex where to find them.

For example, if you have a view for unauthorized users to see, you would simply change **'views => unauthorized'** from **'lex::unauthorized'** to your preferred view.

    /*
    |--------------------------------------------------------------------------
    | Views
    |--------------------------------------------------------------------------
    |
    | Lex comes pre-equipped with views that will work right out of the box.
    | However, you are free to define you own views to use here instead.
    |
    */   
    'views' => [
        'index'         => 'lex::index',            
        'create'        => 'lex::create',
        'show'          => 'lex::edit',
        'edit'          => 'lex::edit',
        'unauthorized'  => 'lex::unauthorized'
    ],

If you don't have anything created yet or are happy with the ones provided you don't need to make any changes to this section.
