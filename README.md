# CS-305

Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?

    This project addressed the needs of Artemis Financial, a financial institution seeking to deploy a secure web application with a RESTful API.


What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?

    I felt I did well to document my findings, with the exception of one array index out-of-bounds issue in an initial code review that may have been exploited in the form of a DoS attack. However, the negative reinforcement of having missed this issue was a great teacher.
    Coding securely from the very beginning of the development process makes us less likely to produce security vulnerabilities that need to be mitigated later in the development process. Leaving all security work to the security testers makes them less likely to catch every minute vulnerability that the programmers introduced.


Which part of the vulnerability assessment was challenging or helpful to you?

    Combing through dependency check reports with 150+ separate vulnerabilities to find false positives was challenging in that it was rather time-consuming and didn't produce any feedback or validation that my selections were airtight.


How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?

    Access control, proper use of HTTPS methods, and input validation all come to mind as methods by which to secure code in development.
    In future, I will continue to use Maven to run dependency checks and to help decide how to mitigate the relevant vulnerabilities.


How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?

    Testing the web application's successful deployment and verifying data transfer via a checksum value confirmed the code's functionality. Static testing in the form of Maven dependency checks before and after editing code helped ascertain no new vulnerabilities were introduced in the process.


What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?

    Maven's dependency checks, along with the National Vulnerability Database (NVD), were very useful in parsing which issues may arise based on the libraries we used.
    I also found Oracle's documentation regarding secure coding practices in Java to be extremely helpful.


Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?

    I would show future employers the screenshots I took in the process of testing the web application's functionality, as well as the captions I wrote to guide the narrative of the testing process.
