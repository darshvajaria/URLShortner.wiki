Redis is used for caching purpose in this project. Redis is key-value database with ability to manipulate
high level data structures. <String,URL> is used as key-value pair. Cache expiration time is set to 10 minutes.

check() method of urlService class is cached. This method checks if longURL is already present in url table. To do so, I need to search longURL field through the url table which may be time consuming. Caching <String, URL> will help speed up the search process.

check() method is called from longToShorturl(). Both of these methods are in urlService class and to achieve caching so that framework understands, new bean of urlService class has been created by calling getBean() method of appContext object(instance of Application Context class).

Spring has @Async annotation to enable asynchronous execution for a given method. @Async will execute it in separate thread i.e. caller will not wait for completion of the caller method. updatePOSTs and updateGETs methods of urlService class class are annoted @Async. This will not make encrypt and decrypt method of urlController to wait for the GET and POST update methods. This also help to speedup requests.