**Database Design**
1. TABLE: url

Columns: longURL (VARCAHAR), shortURL (VARCHAR)(Primary Key),
domainName (VARCHAR), secPassed (BIGINT)

2. TABLE: report

Columns: date (Date) (Primary Key), POST requests (BIGINT), GET requests (BIGINT)

3. TABLE: analytics

Columns: longURL(VARCHAR), domainName (VARCHAR),hash (VARCHAR), clicks (INT), id (INT)
(Primary Key)

hash field of analytics table is indexed. Hash field is deliberately included so that search process
becomes time efficient. Searching on longURL is time consuming task.

**API Calls/Requests**
1. POST Request

URL: https://localhost:8090/URLShortener/createShortURL

Input JSON : {longURL, domainName(optional)}

Output JSON: {longURL, shortURL, domainName}

Processing:

File of longURL is converted into 64 hexadecimal string using SHA-256 algorithm. Java has inbuilt library(java.security.MessageDigest) to execute this algorithm. probableShortURL is domain name + certain consecutive bits of hash. Now a probableshortURL is considered valid or the output shortURL, if it follows any of the two following conditions:

-> There is no conflict as the probableshortURL is completely unique.

-> In case of conflict in url database, the conflicted shortURL must have expired thus the probableshortURL can be used.

What exactly does ‘certain consecutive bits’ mean?

Start with first 8 consecutive characters of hashtext. ShortURL is https + domainName + initial 8 characters. Check for validity, if conflict then consider next 8 bits. A stage will come when we will be considering last 8 bits. After that consider first 9 bits and similarly traverse 64 characters till we get a valid hash. It is guaranteed to get a unique hash because total possibilities of SHA-256 is far more than total number of current URLs.

The expiration time of link is manipulatable. secsPassed column stores the number of seconds passed from 1970 till that moment. Java has inbuilt method to calculate this. If difference between secsPassed of conflicted shortURL and probableshortURL is greater than number of seconds in a year than the conflicted shortURL is expired and
probableshortURL is the output shortURL. Once we get shortURL, we save url object in url table and return url object in JSON format.

Moreover a check method is also defined. If longURL is already present in url database then, there is no need to follow the whole algorithm described above. Just search by longURL in url table and return the tuple updating secPassed field in url table.

2. GET Request

URL: https://localhost:8090/URLShortener/getLongURL?surl=”<input shortURL>”

Input Request Parameter: shortURL

Output JSON: {shortURL, longURL, domainName}

Processing:

shortURL is primary key of url table. url table is searched using the input shortURL through urlDao class. If a tuple is obtained then simply return it (ignoring the secPassed filed) else return no such url exists(no such URL has done POST request or the URL is incorrect). For any shortURL only one longURL can exist at a time. updateAnalytics() method is called to increment number of clicks for the longURL which is mapped with
given shortURL.

3. Report Request

URL: https://localhost:8090/URLShortener/report

Input : /report OR /report/{reportDate} as GET request

Output JSON: {date, POST requests, GET requests}

Processing:
Report is an add on functionality. It gives number of POST requests and number of GET requests for any given day or all the days if no date is specified. Whenever a POST request is executed, update POSTs method increments number in the report table for current date and same for GET request. Java has inbuilt method to get today’s date
which easies the querying process in report table. Passing date as path variable will give output for the particular date.

4. Analytics Request

URL: https://localhost:8090/URLShortener/analytics?surl=”<input shortURL>”

Input: /analytics?surl=”<input shortURL>“

Output JSON: {longURL, domainName, clicks}

Processing:
Analytics give number of clicks for a particular url and domainName pair. longURL for given shortURL is fetched
from url table and domainName is fetched from input shortURL. The reason this needs to be done is given shortURL can have more than one longURL till date, though not simultaneously. 

Consider a case that a user gives two same longURL with different domainName as POST request. File of shortURL will be same just domainName will change. While mapping shortURL to longURL for analytics, both shortURLs will be mapped to same longURL, thus giving conflicting analytics. To avoid this, pair of longURL and domainName has been introduced. 
 
After getting longURL, a hash is generated for it using MD5 algorithm (16 bytes output). Java has inbuilt library for MD5. Reason for hashing is searching on longURL will take more time and moreover indexing on text is bad design thus hash is generated.
SHA-256 is not used because of space constraints. If given hash is already present in analytics table the just increment the clicks else save analytics object and initialise clicks to 1.











