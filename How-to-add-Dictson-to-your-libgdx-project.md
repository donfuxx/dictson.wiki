1. Add the file _dictionary.json_ in the assets/data folder of your [libgdx](https://github.com/libgdx/libgdx/wiki) project (typically the assets folder is inside the android project)

1. Edit the _dictionary.json_ file to configure the language codes that you want to support and add the key-text value pairs that you need. For example if you want to support English and Spanish languages then your _dictionary.json_ file would look like [this example dictionary.json file](https://github.com/donfuxx/dictson/blob/master/dictionary.json)

1. Now inside your core-libgdx project you have to get a [Dictson](https://github.com/donfuxx/dictson/blob/master/Dictson.java) instance in the desired Locale. Usually getting the default Locale is a good idea:

    `Dictson dictson = Dictson.getInstance(Locale.getDefault());`

1. [Dictson](https://github.com/donfuxx/dictson/blob/master/Dictson.java) is now ready to return the texts in the desired language as a String:

    `dictson.get(key);`