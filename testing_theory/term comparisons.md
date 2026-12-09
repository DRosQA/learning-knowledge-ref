### authentication vs authorization
Authentication verifies the identity of a user, service, or device before granting access to a system.
ex. login, token

Authorization determines which resources a user, service, or device can access and which actions they are permitted to perform.
ex. role permissions

### sanity tests vs smoke tests
Sanity testing is a quick, focused testing process performed after receiving a new build with minor changes or bug fixes. They are performed before proceeding to more comprehensive testing of the changes (functional) or the system (regression).
ex. is the login page loading after implementation of login page

Smoke testing is preliminary testing to reveal simple failures severe enough to, for example, reject a prospective software release, covering the most important functionality of a component or system, used to aid assessment of whether main functions of the software appear to work correctly.
ex. is the system building

They are often used interchangeably, but when differentiated, a sanity test determines whether the intended result of a code change works correctly while a smoke test ensures that nothing else important was broken in the process.

### security vs safety
Security prevents unwanted or illegal activity in the software we build and use. It helps ensure that systems are secure during an attack and keeps unwanted intruders out. 
ex. sanitizing user input so they can't bypass their authorization

Safety is a broader term used to indicate whether software is reliable and safe to use.
ex. ensuring software failures don't brick the hardware it runs on