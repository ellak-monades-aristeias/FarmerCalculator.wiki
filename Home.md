Welcome to the FarmerCalculator wiki!

The application uses the [ionic framework](http://ionicframework.com/). The source code contains both files created by the ionic, as well as custom files. Here we will describe the custom files architecture. For an introduction to ionic, see [here](http://ionicframework.com/getting-started/).

The main directory is the `www` directory. It contains the index.html which is the main file of our application. It also contains the `views` folder which contains the views of the various pages and the `js` folder, which contains the controllers.

The ionic framework follows the MVC pattern. Each view is associated with a controller. They communicate with each other through the model.

The main parts of out application are:

* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/index.html: loads the necessary javascript files and provides the top level container for our application.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/FarmCalcModule.js: this javascript file configure the initial state of our application and the correspondence between the views and the controllers.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/SideController.js: provides the functionality that shows or hides the sidebar.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/potisma.html: the view that calculates the time needed in order to complete the watering,
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/PotismaController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/potisma.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/psekasmos.html: the view that calculates the water and the pesticide that is needed in order to spray the field.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/PsekasmosController.js:  the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/psekasmos.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sigkomidi.html: the view that calculates how many kilograms per area have been produced.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/SigkomidiController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sigkomidi.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sporaMeGrammes.html: the view that calculates how much space must have the lines between them.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/SporaMeGrammesController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sporaMeGrammes.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sporaMeKila.html: the view that calculates how many kilograms are needed in order to seed the area of the field.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/SporaMeKilaController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/sporaMeKila.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/granaziaGrammes.html: the view that calculates the gears when we seed with the method of lines.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/GranaziaGrammesController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/granaziaGrammes.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/granaziaKila.html: the view that calculates the gears when we seed with the method of funnel.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/GranaziaKilaController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/granaziaKila.html.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/lipansh.html: the view that calculates how much fertilizer do we need.
* https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/js/LipanshController.js: the controller that performs the calculations for the corresponding view https://github.com/ellak-monades-aristeias/FarmerCalculator/blob/master/www/views/lipansh.html.
