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

     you can give `MAX_NUMBER_OF_TRIES` beforehand to be used at verification. if max no of tries is not given at the time of verification intent fire this value will be used. if no value is passed here and at the time of verification, the default is infinity. (Optional)

     if you pass intent with `OPERATION_TYPE_SET_NEW_PIN` then the pin set before will be destroyed and new pin will be set. if you dont pass any type it will return with error.

     you can send id (`ICON_ID`) if a drawable icon to be set at the pin activity to give it a feel of in-app instance. (Optional)

     you can send a `NUMBER_OF_DIGITS` that the password must be. if you dont pass a max no of digits the default is 15. (Optional)

     the request code is defined to make is easy for operation, `PIN_REQUEST_CODE`.
3. To do verification you have to send a operation type specifically for verification:

        startActivityForResult(new Intent(MainActivity.this, Pin.class)
                                .putExtra(Utils.OPERATION_TYPE, Utils.OPERATION_TYPE_VERIFY_PIN)
                                .putExtra(Utils.MAX_NUMBER_OF_TRIES, 3)
                                .putExtra(Utils.ICON_ID, R.mipmap.ic_launcher)
                        Utils.PIN_REQUEST_CODE);

     To do a pin verification send a operation type as `OPERATION_TYPE_VERIFY_PIN`. and if no previous pin is present in the library it will automatically take you to set a new pin.

     if you want you can send max number of tries for the user. if you dont send any then it will search for max number tries sent during the set new pin. and if not found it will set it to default value infinity. (Optional)

     you can also set a icon at the top if you want. (Optional)

     the request code is set for easy operation.
4. To get the result in `onActivityResult()`

        @Override
        protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);
        if (resultCode == Activity.RESULT_OK) {
            if (requestCode == Utils.PIN_REQUEST_CODE) {
                Log.i("log", "report : " + data.getStringExtra(Utils.REPORT) 
                             + " Report code : " + data.getIntExtra(Utils.REPORT_CODE, 0));
            }

        } else if (resultCode == Activity.RESULT_CANCELED) {
            if (requestCode == Utils.PIN_REQUEST_CODE) {
                Log.i("log", "cancelled" 
                             + "report : "+ data.getStringExtra(Utils.REPORT) 
                             + " report code : " + data.getIntExtra(Utils.REPORT_CODE, 0));
          }
         }
        }

   here you can get the result as `RESULT_OK` or `RESULT_CANCELED` for success and cancelled result respectively. in both the case the `REPORT` contains the success messages or error message and `REPORT_CODE` contains the success code or error code to know what was the error exactly.

5. REPORT_CODE Table

        REPORT CODE                              MESSAGE
        REPORT_CODE_SUCCESS_PIN_SET              new pin setting is successful.
        REPORT_CODE_SUCCESS_PIN_VERIFY           pin verification is successful.
        REPORT_CODE_WRONG_OPERATION_TYPE         wrong operation type is sent or no operation
                                                 type is sent in intent.
        REPORT_CODE_ACTIVITY_CANCELLED_BY_USER   if back button is pressed by user at the pin
                                                 activity.
        REPORT_CODE_MAX_NUMBER_OF_TRIES_REACHED  maximum number is tries is reached and the pin
                                                 verification is not successful.
        REPORT_CODE_KILLED_BY_SYSTEM             the acivity is killed by system for some reason
        REPORT_CODE_BACK_PRESSED_BY_USER         back button is pressed by the user.