Welcome to the crypto wiki!

# System Architecture


# Deployment Procedure
1. Install MongoDB available at https://www.mongodb.com/download-center
2. Run MongoDB according to the instructions for your OS available at https://docs.mongodb.com/manual/installation/
3. Install Tomcat v7.0 server


# Challenges

1. Unable to create a key manually in order to compare the DES Java encrypter to online tools.
2. Plain DES encryption has been used in order to be able to generate always the same key. Thus, Unit Tests can be run successfully on the DES encrypter class.
3. Adding the JavaServer Faces facet to the project. Many plugins had to be installed.
4. Some JAR packages did not carry over to the Web Application automatically. They had to be copied manually from each of their local folders to WebContent/WEB-INF/lib.


# Known Issues

1. MongoDBClient closes the database connection on its finalize() method.
2. MongoDB use can be optimized by using Spring Data for MongoDB. Reference:
http://spring.io/guides/gs/accessing-data-mongodb/
3. Each query submitted from the web page opens three new connections to the database. This can be corrected by creating means of controlling the database current collection being accessed.
4. The application web pages can be made dynamic by using Facelets.