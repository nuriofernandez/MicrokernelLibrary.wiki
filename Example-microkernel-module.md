## Creating an initial startup class.

```java
package org.package.to.mainclass;

import lombok.Getter;
import me.nurio.microkernel.modules.Module;

public class CounterModule implements Module {

    @Getter private String name = "CounterModule";
    @Getter private String author = "Nurio";

    private final Timer timer = new Timer();
    private final AtomicInteger loopCount = new AtomicInteger(0);

    @Override
    public void onEnable() {
        System.out.println("The counting module was started!");

        TimerTask task = new TimerTask() {
            @Override
            public void run() {
                System.out.printf("Looped %d times.%n", loopCount.incrementAndGet());
            }
        };

        timer.schedule(task, 1000L);
    }

    @Override
    public void onDisable() {
        timer.cancel();
        System.out.println("The counting module was stopped!");
    }

}
```

## Setting the initial startup class.

Your jar file should contain a file named `module.yml` with the main classpath. This file should be placed at the root directory of the generated jar file.
```yml
main: org.package.to.mainclass.CounterModule
```