## Installation

This page is intended for installation, please check out the [Usage Page](https://github.com/SmarchSoftware/lex/wiki/Usage) for more information about usage(GUI, CRUD). For Lex Usage please check out the [Lex Usage Page](https://github.com/SmarchSoftware/lex/wiki/Lex-Usage).

#### :black_square_button: Composer

    composer require "smarch/lex"

#### :pencil: Service Provider

Lex uses the [HTML Forms](https://laravelcollective.com/docs/5.1/html) package from the "Laravel Collective" for Html & Form rendering so composer will install that as well if you don't already have it installed _(you probably do...or should)_. Once composer has installed the necessary packages for Lex to function you need to open your laravel config page for service providers and add Lex _(and if necessary the Laravel Collective Html provider)_. To properly function you need to have both service providers referenced : [HTML Forms](https://laravelcollective.com/docs/5.1/html) and Lex.

*config/app.php*
       
       /*
        * Third Party Service Providers
        */
        Collective\Html\HtmlServiceProvider::class, // For Lex Currency Forms to function
        Smarch\Lex\LexServiceProvider::class, // For Lex

#### :pencil: Facades
Next you will need to add the Lex and Forms Facades to your config app file.

*config/app.php*

        /*
        * Third Party Service Providers
        */
        'Form'  => Collective\Html\FormFacade::class,	// required for Lex Forms
        'HTML'  => Collective\Html\HtmlFacade::class,	// required for Lex Forms
        'Lex'	=> Smarch\Lex\LexFacade::class,

#### :card_index: Database Migrations / Seeds

Next you need to add the migration to create the Lex Currency table to hold your game-currency information. From your command prompt (wherever you run your artisan commands) enter the following command <kbd>php artisan vendor:publish</kbd> and then <kbd>php artisan migrate</kbd>. This should properly create your necessary tables AND create the Lex config file *(which allows you to define any views / permissions you wish to change from their defaults)*.

    php artisan vendor:publish
    php artisan migrate

> :exclamation: Optional - DatabaseSeed
> 
> Lex comes equipped with a database seed that can start off your game-currency with some common currencies.
    
    php artisan db:seed --class Smarch\Lex\Seeds\LexTableSeeder     