# Localization

## DateFormat

* d	day-of-month
* M/L	month-of-year
* y	year-of-era
* H	hour-of-day (0-23)
* m	minute-of-hour
* s	second-of-minute
* S	fraction-of-second

<pre>
        Locale loc = new Locale("ta", "IN");

        LocalDateTime ld = LocalDateTime.now();
        DateTimeFormatter dtf = DateTimeFormatter.ofPattern("dd MMM yyyy HH:mm:ss.SSS", loc);
        System.out.println(dtf.format(ld));

        Date dt = new Date();
        DateFormat df = DateFormat.getDateInstance(DateFormat.FULL, loc);
        System.out.println(df.format(dt));

Output: 
05 மே 2021 09:25:00.377
புதன், 5 மே, 2021
</pre>

* when date (d), hour (H), minute (m), second (s) format exceed its format it will throw:

* When not passed to the getInstance() method, the default Locale is used, which is same as the one set by the operating system. If you want to change it, (for example, if you want to generate French format on a US machine), you must create a new Locale("fr", "FR") object and use the following methods to get an appropriate NumberFormat or DateFormat instance -  

NumberFormat: NumberFormat getInstance(Locale locale)  

DateFormat: DateFormat getDateInstance(int style, Locale locale)  

Note that DateFormat does not have getInstance(Locale locale) method.

<pre>
DateTimeFormatter.ofPattern("dd/MM/yyyy HHH:mm:ss.SSS"); // here hour format (H) expressed 3 times (HHH) which is illegal.
</pre>

`Exception in thread "main" java.lang.IllegalArgumentException: Too many pattern letters: H`

### Locale

* There are no setCountry(...) and setLanguage(...) methods defined in Locale class.

* Locale class has 3 public overloaded constructors:
<pre>
Locale(String language)

Locale(String language, String country)

Locale(String language, String country, String variant)
</pre>
Passing blank string is OK and Locale objects are successfully created.

Locale loc = new Locale ("", "", ""); // OK

* Format of resource bundle properties file is:
<pre>
key1=value1
key2=value2
</pre>
> * There must be a newline between 2 pairs of key and value. Colon(:) and Semicolon(;) are not used as separators.
> * Even if value has space in between, double quotes are not used.

* ListResourceBundle has one abstract method: `abstract protected Object[][] getContents();`.
All the concrete sub classes of ListResourceBundle must override this method.

* As all the resource bundles have same key(s), the search order for matching resource bundle is:
<pre>

1. com.udayankhattry.ocp.MyResourceBundle_en_US [1st: Complete, en_US]. 

2. com.udayankhattry.ocp.MyResourceBundle_en [2nd: Only language, en]. 

3. com.udayankhattry.ocp.MyResourceBundle_fr_IT [3rd: Complete Default Locale, fr_IT]. 

4. com.udayankhattry.ocp.MyResourceBundle_fr [4th: Language of Default Locale, fr]. 

5. com.udayankhattry.ocp.MyResourceBundle [5th: ResourceBundle's name without language or country].

If search reaches the 5th step and no matching resource bundle is found, then MissingResourceException is thrown at runtime.

</pre>