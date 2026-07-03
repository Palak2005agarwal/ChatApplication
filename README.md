# Chat Application

A clean, minimalist, and responsive desktop chat application built using **Java Swing** and **Java Socket Programming**. 

This application operates on a Server-Client model, allowing real-time text message exchanges over local sockets. It is configured as a **NetBeans IDE 8.2** compatible project running on **Java 1.8 (JDK 8)**.

---

## Features

- **Clean & Simple UI:** Standard, native desktop application styling (System Look and Feel) replacing custom backgrounds or heavy imagery.
- **Java Socket Programming:** Robust real-time TCP socket communication between a server instance and a client instance.
- **NetBeans IDE 8.2 Compatibility:** Pre-configured project directories, build XML files, and UI layout `.form` files for instant loading and editing in the GUI editor.
- **Self-contained:** No external image resources or dependencies are required to run.

---

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 1.8 (or any newer JDK compiling with `--release 8`)
- NetBeans IDE 8.2 (or any version of NetBeans/Eclipse/IntelliJ supporting standard Ant J2SE projects)

---

## Running the Application

### Using NetBeans IDE
1. Open NetBeans IDE.
2. Go to **File > Open Project** and select the `ChatApplication` directory.
3. Clean and build the project.
4. Run the **Server** first:
   - Expand `Source Packages > com.chat`.
   - Right-click `Server.java` and click **Run File**.
5. Run the **Client**:
   - Right-click `Client.java` and select **Run File**.

### Using the Command Line
1. **Compile the files:**
   ```bash
   javac -d build src/com/chat/*.java
   ```
2. **Start the Server:**
   ```bash
   java -cp build com.chat.Server
   ```
3. **Start the Client (in a separate terminal window):**
   ```bash
   java -cp build com.chat.Client
   ```

---

## Contact

**Developer:** Palak Agarwal  
**Email:** [inagarwalpalak2005@gmail.com](mailto:inagarwalpalak2005@gmail.com)
