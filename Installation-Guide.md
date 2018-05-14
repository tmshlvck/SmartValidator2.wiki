## Prepare the Environment

You will need Maven to build the projects. The SmartValidator2 also requires java 8 and Postgresql database to run. You can select Java openjdk/jre9 to build and run the project, but it will return an error when the SmartValidator2 runs rpki-validator-3 because it only supports up to Java 8.

1. Install Java (specifically to openjdk/jre8 since ripe-validator does not support openjdk/jre9)

   * (For Arch Linux,)

      `$ sudo pacman -S jre8-openjdk-headless jre8-openjdk jdk8-openjdk openjdk8-doc openjdk8-src`

      `$ sudo archlinux-java set java-8-openjdk/jre`

   * (For Debian-based,)

      `$ sudo apt-get install oracle-java8-installer`

      `$ javac -version`


2. Install Postgresql (The database is provided in repository named as database.sql)

   * (For Arch Linux,)

      `$ sudo pacman -S postgresql`

      `$ sudo systemctl enable postgresql.service`

      `$ sudo su - postgres -c "initdb --locale en_US.UTF-8 -D '/var/lib/postgres/data'"`

      `$ sudo systemctl start postgresql.service`

   * (For Debian-based,)

      `$ sudo apt-get install postgresql postgresql-client`


3. Install Maven

   * (For Arch Linux,)

      `$ sudo pacman -S maven`



   * (For Debian-based,)

      `$ sudo apt-get install maven`


## Installation

(Drew's feature/get-jar-working branch)

Now we can download the SmartValidator and build the project. Please make sure you have installed correct version of Java otherwise the SmartValidator will not run correctly.

1. Clone the SmartValidator2 from the Github.

    `$ git clone --recursive -b feature/get-jar-working https://github.com/tmshlvck/SmartValidator2`

2. Change directory to SmartValidator2

    `$ cd SmartValidator2`

3. Package the code into jar format using maven.

    `$ mvn clean package`

4. Run RPKI-Validator (Make sure the default version of Jave is openjdk/jre8)

    `$ java -jar src/main/resources/libs/rpki-validator-3/rpki-validator-3.0.0-SNAPSHOT.jar`

5. Change the directory to target

    `$ cd target`

6. Run SmartValidator2

    `$ java -jar SmartValidator2-SNAPSHOT-with-dependency.jar`

## Trouble Shooting

1. Problem: "Unable to run Spring embedded Tomcat"

   Check the version of openjdk/jre. RIPE-Validator does not support jdk/jre 9, so it is recommended to use jdk/jre 8

    `$ archlinux-java -status`

2. Problem: "Bash: 'mvn' not found"

   See the Environment Preparation section for Maven installation.

3. Problem: Archlinux: cannot run postgresql.service

   Postgresql requires some packages in Archlinux up to date to maintain its functionality, so you need to update & upgrade them.

    `$ sudo pacman -Syu`

