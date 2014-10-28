## bOP documentation

### Introductions

* [Concepts/There is no bOP](Concepts.There-is-no-bOP)

* [Concepts/Extreme Programming](Concepts.Extreme-Programming)

### Testing

* [Test/Language](Test.Language): HTTP and email acceptance testing

* [Test/Unit](Test.Unit): Declarative execution of object methods

### Model

* [Biz/Model](Biz.Model): business logic and persistence

  * [Biz/FormModel](Biz.FormModel): handle changes to the state of the application

  * [Biz/ListModel](Biz.ListModel)

  * [Biz/PropertyModel](Biz.PropertyModel)

* [Biz/Action](Biz.Action): transient business logic 

* [Type](Type)

* [SQL](SQL)

### View

* [UI/Facade](UI.Facade): URI map to the Controller among other things

* [UI/View](UI.View)

  * [UI/Widget](UI.Widget)

  * [UI/WidgetValueSource](UI.WidgetValueSource)

  * [UI/WidgetValue](UI.WidgetValue)

* [UI/ViewShortcuts](UI.ViewShortcuts)

### Controller

* [Agent/Dispatcher](Agent.Dispatcher): Adapters to server APIs (apache)

* [Agent/Task](Agent.Task): The unit of work in an Agent

* [Agent/Request](Agent.Request): key-value store for context of a single (usually HTTP) request

* [ShellUtil](ShellUtil): command line View and Controller

### Concepts

* [Concepts/Automation and Emergence](Concepts.Automation-and-Emergence)

* [Concepts/Statelessness and Coupling](Concepts.Statelessness-and-Coupling)

* [Concepts/Name with Discipline](Concepts.Name-with-Discipline)
