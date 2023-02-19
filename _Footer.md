# Sandbox project

## Progress monitor cleanup

since Neon (4.6)

Before

```java
     void someMethod(IProgressMonitor pm) {
        pm.beginTask("Main Task", 100);
        SubProgressMonitor subMonitor1= new SubProgressMonitor(pm, 60);
        try {
           doSomeWork(subMonitor1);
        } finally {
           subMonitor1.done();
        }
        SubProgressMonitor subMonitor2= new SubProgressMonitor(pm, 40);
        try {
           doSomeMoreWork(subMonitor2);
        } finally {
           subMonitor2.done();
        }
     }
```

After

```java
     void someMethod(IProgressMonitor pm) {
        SubMonitor subMonitor = SubMonitor.convert(pm, "Main Task", 100);
        doSomeWork(subMonitor.split(60));
        doSomeMoreWork(subMonitor.split(40));
     }
```

## Platform status cleanup

<img width="623" alt="image" src="https://user-images.githubusercontent.com/3164220/219946010-db21932a-ac5d-4a96-8aa6-6ade1cdd6b89.png">

<img width="419" alt="image" src="https://user-images.githubusercontent.com/3164220/219945833-0db9d05f-7779-4297-a549-1e366c6e7492.png">

<img width="1078" alt="image" src="https://user-images.githubusercontent.com/3164220/219945899-554a18ca-7f0d-48fa-9d83-d0b898b72386.png">

