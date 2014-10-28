### Automation

* Every time we automate, it buys us time in the future.

* Every time we fail to automate, it steals time from the future.

### Emergence

* Emergence is how complex systems arise out of a multiplicity of relatively simple interactions.

* Multiplicity of simple practices enable a very small team to support many very complex systems.

### Examples of Simple Practices

* The code we write today will be with us ten years from now

* Automate the test.  And test, test, test.

  * We want *code* that *communicates* the intent so *feedback* is automated

  * We'll be changing this code again in the next ten years

  * Time will prove that our first solution was incomplete

* Extreme focus on the business problem -- only write the code we know we need today

  * Our business and our customer's businesses will change fast.  We can't predict how the river will meander.

  * The less we do now, the less we'll have to change when we find out we got it wrong.

* Fail Fast

  * die() as soon as something unexpected happens

  * When something breaks, the stack trace tells us where to fix it

  * Robustness in the large emerges from brittleness in the small

* Less is more and Once and only once

  * fewer lines of code makes a smaller surface area for bugs to attack

  * the more places a function is used, the deeper the *feedback*
 the system provides for that function (robustness emerges from extreme reuse)

* Default behavior should be the most common case

  * Writing a lot of code usually means you're not using the right abstraction

* [Concepts/Name with discipline](Concepts.Name-with-discipline)
