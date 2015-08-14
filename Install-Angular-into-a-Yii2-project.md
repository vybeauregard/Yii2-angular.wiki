Here's a basic walkthrough on how to install Angular into a Yii2 project. We'll assume you've already loaded up Yii2 and you're ready to go!

* [Home](Home)
* [Tutorial](http://vybeauregard.github.io/Yii2-angular)

In `composer.json`:
```
"require": {
    . . . 
    "bower-asset/angular": "*"
    . . . 
}
```
*Make sure there are no trailing commas in this JSON file, otherwise it won't execute.

Now run `composer update` again.

Next, we need to tell Yii to load Angular as part of the site's assets (e.g. jQuery, bootstrap).
`assets/BowerAsset.php`

```
namespace app\assets;
use yii\web\AssetBundle;

class BowerAsset extends AssetBundle
{
    public $sourcePath = '@bower/';
    public $js = [
        'angular/angular.min.js',
    ];
    public $css = [
    ];
    public $depends = [
    //    'app\assets\AppAsset'
    ];
}
```
Finally, in order to tell Yii to load this new `BowerAsset` class, let's add it to the dependencies in `AppAsset`.
`assets/AppAsset.php`

```
public $js = [
  . . .
  'js/application.js'
  . . .
];
public $depends = [
  . . .
  'app\assets\BowerAsset',
  . . .
];

```
Angular should now be loading into your project along with everything else. Check the network tab of your browser's developer tools and refresh to see if `angular.min.js` is loading. It should also be throwing an error because it can't find `js/application.js`. We'll be creating that file later.

* [Return to Wiki](Home)
* [Return to Tutorial](http://vybeauregard.github.io/Yii2-angular)
