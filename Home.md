# Some Useful Snipets 

### Getting Zip Code from the name of the city or a place 

```

public static class GeocoderTask extends AsyncTask<String, Void, String> {

        private Context context;

        public GeocoderTask(Context context) {
            this.context = context;
        }

        @Override
        protected String doInBackground(String... params) {

            Geocoder geocoder = new Geocoder(context);

            try {

                Address address = geocoder.getFromLocationName(params[0], 1).get(0);
                address = geocoder.getFromLocation(address.getLatitude(), address.getLongitude(), 1).get(0);
                return address.getPostalCode();

            } catch (Exception e) {
                Log.e(TAG, "Error getting zip for location. " + e);
                return null;
            }

        }

        @Override
        protected void onPostExecute(String s) {
            super.onPostExecute(s);
            Log.d(TAG, " Got parsed zip : " + s);
        }
    }

```

***

### Verify Android M Permission
**Utility class that wraps access to the runtime permissions API in M and provides basic helper methods.**

```
public static boolean verifyPermissions(int[] grantResults) {
        
// At least one result must be checked.
        if(grantResults.length < 1){
            return false;
        }

        // Verify that each required permission has been granted, otherwise return false.
        for (int result : grantResults) {
            if (result != PackageManager.PERMISSION_GRANTED) {
                return false;
            }
        }
        return true;
    }

```

***

### Check for GPS enabled/disabled

```
   public static boolean isGPSEnabled(final Context context) {

        LocationManager manager = (LocationManager) context.getSystemService(context.LOCATION_SERVICE);
        
        if (!manager.isProviderEnabled(LocationManager.GPS_PROVIDER)) {
            return false;
        } else {
            return true;
        }

    }

```

***

### Convert Input Stream to String 

```
    public static String inputStreamToString(InputStream inputStream, String charsetName) throws IOException {

        StringBuilder builder = new StringBuilder();
        InputStreamReader reader = new InputStreamReader(inputStream, charsetName);
        
        char[] buffer = new char[BUFFER_SIZE];
        int length;

        while ((length = reader.read(buffer)) != -1) {
            builder.append(buffer, 0, length);
        }

        return builder.toString();

    }

```

***

### Check for telephony with the help of reflection

```
public static boolean hasTelephony(Activity context) {
        
        boolean hasTelephony;
        try {
            TelephonyManager tm = (TelephonyManager) context.getSystemService(Context.TELEPHONY_SERVICE);
            if (tm == null) {
                hasTelephony = false;
                return hasTelephony;
            }

            PackageManager pm = context.getPackageManager();
            Method method;

            Class<?>[] parameters = new Class<?>[1];
            parameters[0] = String.class;
            method = pm.getClass().getMethod("hasSystemFeature", parameters);
            Object[] parm = new Object[1];
            parm[0] = PackageManager.FEATURE_TELEPHONY;
            Object retValue = method.invoke(pm, parm);
            if (retValue instanceof Boolean) {
                hasTelephony = (Boolean) retValue;
            } else {
                hasTelephony = false;
            }
        } catch (Exception e) {
            Log.e("HasTelephony", "Exception hasTelephony = false " + e);
            hasTelephony = false;
        }

        return hasTelephony;
    }

```

***

### Get Typeface-Used when you want to set a custom typeface to your Text fonts 

```
    public static Typeface your_Method_Name(Context context) {

        Typeface  someTypeface;

        AssetManager mgr = context.getAssets();
        someTypeface = Typeface.createFromAsset(mgr, "fonts/your_font.ttf");

        return someTypeface;

    }

```

***
