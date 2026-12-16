![Alexis Balboteo — Mobile apps and backend development](./capas.svg)

## 👋 About Me

I'm **Alexis Balboteo**, a second-year Multiplatform Application Development (DAM) student at IES Playamar, Spain.

I'm passionate about **mobile development, backend systems and problem solving**. I enjoy building applications, exploring new technologies and understanding how software works behind the scenes.

My goal is to become a versatile software developer, creating efficient, reliable and user-friendly applications.

[![CV](https://img.shields.io/badge/View_My_CV-00B6DA?style=for-the-badge&logo=readme&logoColor=white)](./Alexis_Balboteo_CV.pdf)
[![GitHub](https://img.shields.io/badge/My_Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Balboteo-Alexis?tab=repositories)

## 🛠️ Tech Stack

**Languages & Databases**

[![My Skills](https://skillicons.dev/icons?i=java,python,dart,mysql)](https://skillicons.dev)

**Tools & Environments**

[![My Skills](https://skillicons.dev/icons?i=git,github,vscode,eclipse)](https://skillicons.dev)

## 💻 From My Code

### Concurrent TCP Server · Java 21

One of my networking exercises, where I implemented a TCP server capable of handling multiple clients simultaneously using virtual threads.

```java
try (ServerSocket serverSocket = new ServerSocket(PORT);
     ExecutorService pool = Executors.newVirtualThreadPerTaskExecutor()) {

    System.out.println("Servidor QOTD TCP escuchando en el puerto " + PORT);

    while (true) {
        Socket client = serverSocket.accept();
        pool.submit(() -> handleClient(client));
    }
}
```

The server assigns a virtual thread to each connection, allowing multiple clients to receive random quotes concurrently.

`Java 21` `TCP/IP` `Sockets` `Concurrency`

[View source code ↗](https://github.com/Balboteo-Alexis/Balboteo_DAM_2/blob/main/Programacion%20Servicios%20PsP/Cliente_servidor_java/src/cliente_servidor/Servidor.java) · [Explore all my exercises ↗](https://github.com/Balboteo-Alexis/Balboteo_DAM_2)

## 🚀 Next Project — Mobile Notes App

A cross-platform mobile application for creating, organising and synchronising personal notes through a REST API.

**Planned features**

- User authentication.
- Create, edit and delete notes.
- Database persistence.
- Synchronisation across devices.

**Planned technologies**

[![Next Project](https://skillicons.dev/icons?i=flutter,dart,python,fastapi,postgres)](https://skillicons.dev)

> 🟡 Status: Planning

---

<p align="center">
  <i>Always learning, always building.</i>
</p>
