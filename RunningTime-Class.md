The RunningTime class is an object used to store the different parts of a time string. 

### Attributes
* int Milliseconds; private, stores the milliseconds component of the class   
* int Seconds; private, stores the seconds component of the class   
* int Minutes; private, stores the minutes component of the class   
* int Hours; private, stores the hours component of the class   

***

### Methods
* RunningTime(); public, constructor
* RunningTime(QString); public, parameter constructor
* int testFunction(); public, function merely used for test purposes, no actual usage
* virtual ~RunningTime(); public, destructor
* void setMilliseconds(int); public, setter for the Milliseconds attribute
* void setSeconds(int); public, setter for the Seconds attribute
* void setMinutes(int); public, setter for the Minutes attribute
* void setHours(int); public, setter for the Hours attribute
* QString toString(); public, function used to convert the object into a human-readable string
* int returnMilliseconds(); public, getter for the Milliseconds attribute
* int returnSeconds(); public, getter for the Seconds attribute
* int returnMinutes(); public, getter for the Minutes attribute
* int returnHours(); public, getter for the Hours attribute
* bool operator ==(RunningTime); public, operator overload for comparison of RunningTime objects. Compares to see if all attributes are equal to each other from another RunningTime object, returning true if so.
* bool operator !=(RunningTime); public, operator overload for comparison of RunningTime objects. Compares to see if any single attribute is different from  another RunningTime object, returning true if so.
* bool operator <(RunningTime); public, operator overload for comparison of RunningTime objects. Compares to see if the time is simply less than another RunningTime object. This returns true if the first object has a smaller time than the other.
* bool operator >(RunningTime); public, operator overload for comparison of RunningTime objects. Compares to see if the time is simply greater than another RunningTime object. This returns true if the first object has a larger time than the other.