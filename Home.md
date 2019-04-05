:1st_place_medal: Welcome to the Identity Solution wiki :1st_place_medal: 

# API Context Guide

In order to bring the API schema to life (https://app.swaggerhub.com/apis/GBGPLC)!  In this page you will find the context around using the API, like what calls to make and when, what fields to use and why.

## Intro to the Verification Services

These are services that can be used to verify the identity of an individual.  Which services to use and when will be covered shortly.
### Verify_Document

This service will take and process document images (pictures of identity documents e.g. Passports) in order to validate their appearance and content.
### Verify_People

This service will take and process personal data in order to authenticate it against trusted data sources (e.g. Electoral Registers).
### Liveness_Result

This service will take a video stream of an individual’s face and prompt the individual to perform some real time actions (e.g. asking the individual to frown) in order to assess whether the individual is actually there at the time of verification.
### Facematch

This service will take and process a ‘selfie’ image of an individual (e.g. a portrait picture of the individual being verified) in order to match their face against a document with the individual’s face on it (e.g. a Passport).


## Other Services

### Verification_History

This service will hold all the results of verification services used (e.g. the Verify_Document results) in order that a history of the verifications against an individual can be retrieved.


## What Services to Use

So which services should we use to identify an individual?  Firstly this is a business decision depending on such things as regulations, cost, risk, customer experience, channel etc.  We can however give you a few recommended combinations, to make this assessment easier and a place to start conversations from.

### Document Led Process

A document led process would involve capturing a document image as the first stage.

**Step 1.  Verify_ Document** 

We would recommend using the Verify_Document process to validate the document image and extract information from the document for authentication processes.  We would also recommend using the mobile channel for this process (because the Mobile SDK makes it easy to capture good document images for maximum success whilst providing a good customer experience). 

**Step 2.  Facematch**

We would recommend using the Facematch service to reduce the risk that an individual using the document is not the individual who owns the document.

**Step 3.  Liveness**

We would recommend using the Liveness test to reduce the risk that an individual using the document is not present at the time (and a simple picture image of their face was used during the Facematch process).

**Step 4. ?Capture_Address?**

If the Document collected doesn’t contain an address then we would recommend using the ?Capture_Address? process to collect a valid and well formatted address, so that the next recommended step of Verify_People can be carried out with maximum chance of success.

**Step 5.  Verify_People**

We would recommend using the Verify_People process to authenticate the information taken from the document(s) submitted earlier and additional information collected about the individual.  We would also recommend using the cleanse option on the address data if the document collected in step 1 had an address (if it didn’t then the previous step of ?Capture_Address? should be used).  

### Database Led Process

A database led process would involve capturing a data at the first stage.

**Step 1.  ?Capture_Address?**

We would recommend using the ?Capture_Address? process to collect a valid and well formatted address, so that further steps have maximum chance of success when comparing or using this address.

**Step 2.  Verify_People**

We would recommend using the Verify_People process to authenticate the data collected about individual.

**Step 3.  Verify_ Document** 

We would recommend using the Verify_Document process to complement or supplement the previous step of Verify_People process.  In complementing, this step can add further verification to the individual.  In supplementing, this step can be used as an exception process (for individuals who did not authenticate successfully through the previous step).  We would further recommend using the mobile channel for this process (because the Mobile SDK makes it easy to capture good document images for maximum success whilst providing a good customer experience). 

**Step 4.  Facematch**

We would recommend using the Facematch service to reduce the risk that an individual submitting a document is not the individual who owns the document.

**Step 5.  Liveness**

We would recommend using the Liveness test to reduce the risk that an individual submitting the document is not present at the time (and a simple picture image of their face was used during the Facematch process).


## The Input Parameters

The input parameters for the services and their use is as follows:

### Verify_Document

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service requires an image (represented in full binary) that will be a captured copy of the document from the individual.  Since some documents contain multiple sides (e.g. a European ID Card) with information relevant to verification, either side can be submitted to begin with (an optional action to capture the other side will result and the document-id should be used when submitting the next side).
The service also requires a tolerance setting to be set.  This tolerance setting represents the appetite of risk the business views accepting a fraudulent document holds (and should therefore be considered carefully).  Guidance will be given during the configuration phase, to help chose the best tolerance setting; however in simple terms:

•	Default – allows the validation process to accept a degree of errors from reading the document

•	Medium – allows the validation process to accept a low degree of errors on reading some areas of the document

•	Strict – does not allow the validation process to accept reading errors


### Verify_People

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service has an option on whether to perform the address cleaning process.  If the address capture service hasn’t been used then we recommend that this cleanse is performed (set to on) so that success can be maximised in this verification.
The service has a number of data fields about the individual which are all optional and dependent on what checks (e.g. Electoral Register Database) and which country (e.g. UK) are being used to authenticate the individual.  We would recommend a minimum of Name, DOB and Address data fields, which are:

•	First Name

•	Middle Names

•	Last Names

•	Birth Date

•	Addresses - Current Address


Other data fields that are available and should be considered are:

•	Title

•	Gender

•	Phones

The service has document data components that can also be submitted (depending on whether the checks and/or country require them):

•	Passport

•	DrivingLicence

•	EuropeanIDDocument
		
•	AustralianMedicareDocument


### Liveness_Result

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
Since this service is simply collecting the result of a process performed by the Mobile SDK on the device used, only a timestamp and the result is required.  The result will have one of the following values:

•	Passed – meaning the liveness test successfully checked that the individual was present

•	Failed – meaning the liveness test did not indicate that the individual was present

•	Interrupted – meaning the liveness process started but was not completed fully

•	Undefined – meaning a different result to the above was reached


### Facematch

If this service is used in a journey of verifications for an individual then a Person ID is used to tie the steps together for that individual.  You may also optionally submit a customer reference (which will be an alternative way to tag the verification e.g. a username).
This service requires a document image reference, so that the face can be matched to a previously submitted document.
This service also requires an image (represented in full binary) that will be a captured selfie of the individual.



## Glossary



Validate
> Checking whether something is typed/read/formatted correctly

Authenticate
> Checking whether something is real/genuine according to trusted information

Channel
> The device/way an individual will interact with your process (e.g. using mobile smart phone)

Risk
> In the verification world, assessing the risk involves balancing the process against preventing fraud (e.g. balancing customer experience over fraud)

Individual
> This is the person being verified


