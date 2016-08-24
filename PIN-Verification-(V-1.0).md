##PIN Verification (V 1.0)

Ever wanted to add an extra layer of security to your android app. give a pin verification to your android app. do the pin verification each time the user enter the app. just add this project to your android app. and with few lines you are good to go for adding an security layer to your application.

###what you can expect here -
1. Set a new pin for a user with a single line.
2. You can either set the number of digits in pin or the default is 15.
3. To get a feeling of native page, you can set your app icon to the library by passing a id of the drawable.
4. You can set the number of tries for a user to verify the pin or it is infinity by default.
5. You can get all result in startActivityForResult() with the specific error or success message.

###How to use
1. Importing

      You can add the `lib` module from this git project to you application. and compile it in your app gradle.

      To do it through dependency do following steps:-

       In the project level gradle-

        allprojects {
		repositories {
			...
			maven { url "https://jitpack.io" }
           }
        }

       In the app level gradle-

        dependencies {
	        compile 'com.github.sagarnayak:MPinVerification:1.0'
        }
2. To start the pin verification you can specifically start the activity with setNewPin. to do this:

        startActivityForResult(new Intent(MainActivity.this, Pin.class)
                                .putExtra(Utils.OPERATION_TYPE, Utils.OPERATION_TYPE_SET_NEW_PIN)
                                .putExtra(Utils.MAX_NUMBER_OF_TRIES, 3)
                                .putExtra(Utils.ICON_ID, R.mipmap.ic_launcher)
                                .putExtra(Utils.NUMBER_OF_DIGITS, 4),
                        Utils.PIN_REQUEST_CODE);