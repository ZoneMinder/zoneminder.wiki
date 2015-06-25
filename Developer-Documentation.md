Initially the developer documentation area should contain coding standards and general design documentation.

Please note that this is just a start, and do not take what you read here as gospel.

## Remote Camera API structure
Implementations of a remote camera should follow these guidelines in order to exhibit the correct behaviour.
The following pseudo-code outlines how zmc works.

    PrimeCapture()
    while ( true ) {
       // PreCapture does connect, so loop until successful connection
       while ( ! PreCapture() ) {
          if ( ! PrimeCapture() ) {
              exit
          }
       }
       Capture()
       PostCapture()
    }


###PrimeCapture

This function should not connect to the camera, it should only setup whatever initial state is required.

###PreCapture

This function should handle connection.  A successful return means that the camera is ready to do a capture.

###Capture

This function does the capture. 
Return values:
><0 Failure, please reset and re-connect
>0 success
>1 failed but just retry.

###PostCapture
Do whatever needs to be done before the next capture attempt.