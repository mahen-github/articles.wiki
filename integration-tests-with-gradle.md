
Add the configurations
    configurations {
        integrationTestImplementation.extendsFrom testImplementation
        integrationTestRuntimeOnly.extendsFrom testRuntimeOnly
    }

Add the source sets
`    sourceSets {`
        `integrationTest {`
            `java.srcDir file('src/integrationTest/java')`
            `resources.srcDir file('src/integration-test/resources')`
            `compileClasspath += sourceSets.main.output`
            `runtimeClasspath += sourceSets.main.output`
        `}`
    `}`



