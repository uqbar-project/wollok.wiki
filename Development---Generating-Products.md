# Generating Products #

To generate the products locally you need to run the following two commands


Build all the code into jars
```bash
cd org.uqbar.project.wollok.releng
mvn clean install
```

Then generate the product by packaging with our two profiles

```bash
 mvn -PuploadProducts,uploadRepo package
```

The products should now be available in

```bash

```