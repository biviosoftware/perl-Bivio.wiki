## There is no bOP

  "No man ever steps in the same river twice.  For it's not the same river and he's not the same man." - Heraclitus

* We didn't set out to write a framework when we started in 1999.

* bOP has undergone more than ten years (as of April 2010) of
*continual evolution*
 under the duress of real business needs.

* Our shared code supports projects of varying complexity in diverse domains.  For example:

  * [www.zoescore.com](http://www.zoescore.com/#www.zoescore.com) pre-marital questionnaire and complex PDF report generation 

  * [www.impactoneducation.org](http://www.impactoneducation.org) online donations and grant application and scoring

  * [www.boltage.org](http://www.boltage.org) alternative transportation incentive program

  * [www.sensorimotorpsychotherapy.org](http://www.sensorimotorpsychotherapy.org) online course registration including online video delivery of course materials

  * [www.bivio.com](http://www.bivio.com) investment club accounting, taxes, and communications 

* Very small team.  Lots of automation.

### Continual Evolution  
11/20/2001 to 4/1/2010 
*(releases prior to 11/20/2001 were internal to [www.bivio.com](http://www.bivio.com))*:

* 250 classes then, 850 classes now

* 758 releases

* Median days between releases: 1

![releases](http://www.bivio.biz/bopdocs/bp/releases.png)

### bOP is a state of mind

* It's a mistake to try to get your head around the entire framework (two rock-star programmers with a ten-year head start, and code under continual evolution).

* Instead, play dumb and troubleshoot.

* For example, Rob and Paul don't assume they understand what the problem is.  They read the stack trace carefully.  Our code is written to fail fast, so the error should be high in the stack trace.  Look there first.

* Fix the first failing test.  Then check the tests.  The other failures are probably related.

* The only truth is what the code actually does.

* Comments can lie.  Code cannot.  If the code is wrong, we eventually find out about it and fix it.  There's no similar force acting on comments.

* You absolutely have to be willing to 
*study*
 the code.

* Every bit of code is dense.  Only a few lines, but still a lot to study in every few lines.
