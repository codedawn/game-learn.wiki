# 1.
```
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by FernFlower decompiler)
//

package com.xinyue.hot.agent;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.lang.instrument.ClassDefinition;
import java.lang.instrument.Instrumentation;

public class GameServerAgent {
    public GameServerAgent() {
    }

    public static void agentmain(String args, Instrumentation inst) throws Exception {
        System.out.println("agent 启动成功");
        String className = "";
        String fileName = "";

        try {
            String[] argsList = args.split(",");
            className = argsList[0];
            fileName = argsList[1];
        } catch (Exception e) {
            e.printStackTrace();
            System.out.println("AgentMain:" + args);
            return;
        }

        Class<?>[] allClass = inst.getAllLoadedClasses();

        for(Class<?> c : allClass) {
            System.out.println(c.getName());
            if (c.getName().equals(className)) {
                File file = new File(fileName);

                try {
                    byte[] bytes = fileToBytes(file);
                    System.out.println("文件大小：" + bytes.length);
                    ClassDefinition classDefinition = new ClassDefinition(c, bytes);
                    inst.redefineClasses(new ClassDefinition[]{classDefinition});
                } catch (IOException e) {
                    e.printStackTrace();
                }

                System.out.println("转换代码。。。");
            }
        }

        System.out.println("热更新成功....");
    }

    public static byte[] fileToBytes(File file) throws IOException {
        FileInputStream in = new FileInputStream(file);
        byte[] bytes = new byte[in.available()];
        in.read(bytes);
        in.close();
        return bytes;
    }
}
```

```
//
// Source code recreated from a .class file by IntelliJ IDEA
// (powered by FernFlower decompiler)
//

package com.xinyue.hotupdate;

import com.sun.tools.attach.AgentInitializationException;
import com.sun.tools.attach.AgentLoadException;
import com.sun.tools.attach.AttachNotSupportedException;
import com.sun.tools.attach.VirtualMachine;
import com.sun.tools.attach.VirtualMachineDescriptor;
import java.io.IOException;

public class HotUpdateMain {
    public HotUpdateMain() {
    }

    public static void main(String[] args) throws AttachNotSupportedException, IOException, AgentLoadException, AgentInitializationException, InterruptedException {
        for(VirtualMachineDescriptor descriptor : VirtualMachine.list()) {
            if (descriptor.displayName().contains(args[0])) {
                String pid = descriptor.id();
                VirtualMachine vm = VirtualMachine.attach(pid);
                vm.loadAgent(args[1], args[2]);
            }
        }

    }
}
```

