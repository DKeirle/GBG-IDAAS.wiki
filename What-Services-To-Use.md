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



