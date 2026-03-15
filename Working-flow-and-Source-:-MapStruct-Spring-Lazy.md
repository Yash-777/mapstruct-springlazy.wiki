MapStruct Spring Lazy adds additional @Lazy Annotation to every Mapper, which is referenced with uses. Adding @Lazy can break a circular references


Add below where the mapstruct-processor is added at Compiler plugin.

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.8.1</version>
            <configuration>
                <source>1.8</source> <!-- depending on your project -->
                <target>1.8</target> <!-- depending on your project -->
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${org.mapstruct.version}</version>
                    </path>
                    <path>
                        <groupId>io.github.anweber</groupId>
                        <artifactId>mapstruct-springlazy</artifactId>
                        <version>1.0.0</version>
                    </path>
                    <!-- other annotation processors -->
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

Use springlazy as componentModel

springlazy: the generated mapper is a singleton-scoped Spring bean and can be retrieved via @Autowired and @Lazy
```java
@Mapper( componentModel = "springlazy",  uses = { FooMapper.class })
public interface BarMapper {
    Bar toBo(BarDto dto);
    BarDto toDto(Bar obj) ;
}
```


> `src/main/resources/META-INF/services/org.mapstruct.ap.internal.processor.ModelElementProcessor`

```java
io.github.anweber.mapstruct.processor.LazySpringComponentProcessor
```


> `src/main/java/io/github/anweber/mapstruct/processor/LazySpringComponentProcessor.java`

```java
package io.github.anweber.mapstruct.processor;

import java.util.ArrayList;
import java.util.List;
import org.mapstruct.ap.internal.model.Annotation;
import org.mapstruct.ap.internal.model.Mapper;
import org.mapstruct.ap.internal.processor.SpringComponentProcessor;


public class LazySpringComponentProcessor extends SpringComponentProcessor  {

  @Override
  protected String getComponentModelIdentifier() {
    return "springlazy";
  }

  @Override
  protected List<Annotation> getMapperReferenceAnnotations() {
    var annotations = new ArrayList<>(super.getMapperReferenceAnnotations());
    annotations.add(lazy());
    return annotations;
  }

  @Override
  protected List<Annotation> getDelegatorReferenceAnnotations(Mapper mapper) {
    var annotations = new ArrayList<>(super.getDelegatorReferenceAnnotations(mapper));
    annotations.add(lazy());
    return annotations;
  }

  private Annotation lazy() {
    return new Annotation( getTypeFactory().getType( "org.springframework.context.annotation.Lazy" ) );
  }
}
```
