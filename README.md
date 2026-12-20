# CS-305-Portfolio
CS 305 Artemis Financial Portfolio

## Artemis Financial Portfolio Reflection

### Client and Software Requirements

Artemis Financial was a financial consulting company that provided individualized savings, retirement, investment, and insurance plans. The company wanted to improve the security of its software, particularly when handling sensitive client and financial information. My goal was to identify security vulnerabilities and implement secure communication and data verification methods to protect the application.

### Finding Vulnerabilities and the Importance of Secure Coding

I was able to identify potential vulnerabilities through code reviews and OWASP Dependency-Check. I learned how important it is to look beyond whether an application works and also consider how secure it is. Secure coding protects sensitive information, reduces the risk of attacks, and helps maintain customer trust. For a financial company like Artemis Financial, security is especially important because protecting client information is essential to its business.

### Challenging or Helpful Parts of the Vulnerability Assessment

One of the more challenging parts was understanding the vulnerability reports and figuring out which issues needed attention. Using OWASP Dependency-Check helped me identify vulnerable dependencies and understand how third-party libraries can affect an application's security. It also helped me become more comfortable reading vulnerability reports and understanding their importance.

### Increasing Layers of Security

I increased security by implementing SHA-256 checksum verification to help ensure data integrity. I also generated a self-signed certificate using Java Keytool and configured HTTPS to provide secure communication through the application. In future projects, I would continue using OWASP Dependency-Check and vulnerability databases to identify risks and determine appropriate mitigation techniques.

### Ensuring Functionality and Security

I tested the application throughout the development process to make sure the security improvements did not interfere with its functionality. After implementing the checksum and HTTPS configuration, I ran the Spring Boot application and tested the verification endpoint through the browser. I also ran Dependency-Check again to look for vulnerabilities after making changes. This helped me verify that the application was still functional and identify remaining dependency issues.

### Resources, Tools, and Coding Practices

Some of the tools I used included Java, Maven, Spring Boot, OWASP Dependency-Check, and Java Keytool. I also gained experience with SHA-256 hashing, HTTPS configuration, digital certificates, and secure coding practices. These tools and concepts will be useful in future development projects, especially when working with applications that handle sensitive information.

### Showcasing My Work to Future Employers

I would show future employers my completed Artemis Financial Practices for Secure Software Report along with the security improvements I implemented in the application. This project demonstrates my ability to review existing code, identify security risks, implement encryption-related security measures, test functionality, and document technical work. It also shows my understanding of how security fits into the software development process.
