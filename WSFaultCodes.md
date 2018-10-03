**`2`** - `user not authorized [Fault.AUTH]`::
   missing/unknown user and/or missing/invalid password provided

 **`3`** - `operation not valid [Fault.INVALID_OP]`::
   invalid operation

 **`4`** - `identifier missing [Fault.ID_MISSING]`::
   missing identifier

 **`5`** - `identifier unknown [Fault.ID_UNKNOWN]`::
   unrecognized identifier

 **`6`** - `no record(s) [Fault.NO_RECORD]`::
   query returned no records


 **`7`** - `no record(s) created [Fault.NO_REC_CR]`::
   requested records were not created

 **`8`** - `status unknown [Fault.STAT_UNKNOWN]`::
   unknown status

 **`9`** - `no IMEX id [Fault.NO_IMEX]`::
   IMEx identifier missing

**`10`** - ` unknown user [Fault.USR_UNKNOWN]`::
   passed user parameter does not specify a known user

**`11`** - ` unknown group [Fault.GRP_UNKNOWN]`::
   passed group parameter does not specify a known group

 **`12`** - `...` ::
    ...

 **`98`** - `operation not supported [Fault.UNSUP]`::
   operation not (yet) supported

 **`99`** - `internal server error [Fault.UNKNOWN]`::
   error not recognized by the server


**NOTE:** Faults are predefined in _edu.ucla.mbi.imex.central.ws.server.Fault_
