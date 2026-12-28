# Application Sessions and Scopes Management Practices (ASSMP)

As a general rule of thumb, one session should be accountable for only one principle purpose and scope. Clear and explicit management is essential for clarity of application architectures and frameworks. When there are different components responsible for their own separated responsibilities, distinct application sessions to further clarify this framework is important. This shall reduce unnecessary unavailability of service and loss of matters.

A session may represent a logical processing thread, an asynchronous task, or a subprocess. All of these are related to organization of control flows. One session shall not exceed its desired scopes of purposes and jobs, such that a failure of a session may not always lead to interruption to another running task for another major scope.
