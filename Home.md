# Some Useful Snipets 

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

### Get Typeface-Used when you want to set a custom typeface to your Text fonts 

```
    public static Typeface your_Method_Name(Context context) {

        Typeface  someTypeface;

        AssetManager mgr = context.getAssets();
        someTypeface = Typeface.createFromAsset(mgr, "fonts/your_font.ttf");

        return someTypeface;

    }

```