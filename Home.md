# Welcome to my DemoTautoAPI wiki!

Ce projet comprend des exemples d'utilisation de REST Assured en Java , avec une classe de service dédiée pour gérer les requêtes REST. 
Voici un exemple de code avec RestAssured en utilisant une classe de service pour effectuer des requêtes GET et POST.

## Configuration Maven
Ajouter la dépendance RestAssured dans votre fichier pom.xml :
```
<dependency>
    <groupId>io.rest-assured</groupId>
    <artifactId>rest-assured</artifactId>++
    <version>5.1.1</version>
    <scope>test</scope>
</dependency>
```

## Exemple de classe de service
Voici une classe de service dédiée pour gérer les requêtes REST :

```
package org.example.services;
import io.restassured.RestAssured;
import io.restassured.response.Response;

/**
 * Une classe de service dédiée pour gérer les requêtes REST :
 * RestRequestService : Cette classe contient des  méthodes pour gérer les requêtes  REST telle que  GET et POST en utilisant RestAssured.
 * Elle prend en paramètre une baseUri qui est utilisée pour toutes les requêtes.
 */
public class RestRequestService {
    private String baseUri;

    public RestRequestService(String baseUri) {
        this.baseUri = baseUri;
        RestAssured.baseURI = baseUri;
    }

    public Response getRequest(String endpoint) {
        return RestAssured
                .given()
                .when()
                .get(endpoint)
                .then()
                .extract()
                .response();
    }

    public Response postRequest(String endpoint, String body) {
        return RestAssured
                .given()
                .header("Content-Type", "application/json")
                .body(body)
                .when()
                .post(endpoint)
                .then()
                .extract()
                .response();
    }
}

```
## Additional Resources

[Markdown Guide](https://www.markdownguide.org/cheat-sheet),
[Documentation GitHub](https://docs.github.com/fr/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


