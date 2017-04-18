Welcome to the datagen wiki!

datagen is a tool used to create synthetic PII (personally identifiable information).  Data of this sort can be useful for testing a wide variety of applications, which might otherwise be tested using real world personal information.  The use of real world data outside of production domains may expose a company to unacceptable risks.

While the data is not REAL, it does resemble data which would be used in a production environment.  The resemblance is built using statistical models based on real world data.  More specifically,

* Name frequencies (male and female first names, surnames) are taken from distributions observed in (publicly available) US Census data.
* Address distributions are real world addresses taken from the USASpending.gov website.  In most cases, these addresses can be standardized using USPS postal rules.
* DOBs can be derived using distribution functions for a population (this is currently implemented as a very simple, flat distribution).
* Phone numbers are randomly generated.  In the near future, distributions of area codes associated with zip codes taken from the USASpending.gov data will be used to provide realistic "local" phone numbers.  Invalid exchanges and numbers are avoided.
* National ID numbers (eg, social security numbers in the US) are generated randomly.  Like phone numbers, known invalid ranges are avoided.
* Account (trade) data can be simulated by intelligently creating random values.  To some extent BIN (bank identification numbers) and the Luhn check digits are valid.

This data may be serialized into either a CSV or JSON format.  Either format may be readily consumed by commercial or OSS ETL tools, such as Pentaho, for additional refinement.

Creating world relationships (husband/wife, roommate, etc) in the data is an item scheduled for development.  Likewise, the ability to introduce real-world errors (spelling errors such as transpositions, missed characters, suppression of some part of the entity to simulate unreported data, etc) should be available soon.

Additional sources of data, and especially foreign (non-US) sources, are welcome provided that they are available in the public domain.



