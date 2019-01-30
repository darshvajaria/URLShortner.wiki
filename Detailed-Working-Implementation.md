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

URL: https://localhost:8090/URLShortener/post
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












