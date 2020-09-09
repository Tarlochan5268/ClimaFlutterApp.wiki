Welcome to the **Clima Flutter App** wiki!
# Observations
- Used [GeoLocater](https://pub.dev/packages/geolocator) Package and its permissions to _**info.plist**_ for IOS and _**Manifest.xml**_ for Android.
- **Async** has to be declared on function if we have to use **await** keyword.
- **Future** Keyword is similar to Promises and Receipts.
- _**Stateless**_ widgets Only have build() Method.
- **_Stateful_** Widgets have initState() , build() and Deactivate().
- _**Exception Handling**_ : try { // do something } catch (e) { //catch an exception occured }
- _**Alternative way**_  (using **Null Aware Operator** ) : "SomeVariable which can be Null OR Error"  ??  "Default Value"
- throw 'String' -> will make an error in Logcat
- **Mixins** are very useful as it is similar to interface 
- **Status Code** From Response: 1xx(_Informational_) , 2xx(_Success_) , 3xx(_Redirection_) , 4xx(_Client Error_) , 5xx(_Server Error_)
- var 'variabeName' = **decodeJSON**('HTTPResponsevariableName') -> returns _**dynamic**_ data type
