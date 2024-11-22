# Build a business internal application

Creating business-internal applications common task, B2B or B2C applications often have a number of internal-only applications to help administer them.

---

## Challenges

Before diving into solutions, it's essential to understand the common problems businesses face when developing internal applications:

1. **Compatibility and Accessibility**:
   - Employees may use various devices and operating systems, from desktops to mobile phones.
   - Ensuring seamless access across platforms can be challenging.

2. **Development and Maintenance Costs**:
   - Developing and maintaining an application is resource-intensive, especially for smaller businesses.

3. **User Experience**:
   - Internal tools must prioritize usability to ensure employees adopt them effectively.

4. **Scalability and Security**:
   - The application should scale with business growth and maintain robust security for sensitive internal data.

5. **Time-to-Market**:
   - Businesses often require solutions quickly to address immediate operational needs.

---

## Solutions

Two primary solutions for internal applications are **web-based solutions** (internal websites) and **desktop applications**.

### Internal Websites
- Accessible through browsers, internal websites can function as a central hub for business operations.
- They can be hosted on internal servers or accessible through the cloud.

**Pros**:
- Platform-independent: Accessible from any device with a browser.
- Easier updates: Changes are deployed centrally, requiring no client-side updates.
- Cost-effective: Typically cheaper to develop and maintain.

**Cons**:
- Limited offline functionality: Most websites require internet access to function.
- Performance constraints: Complex operations may be slower compared to desktop apps.
- Security risks: Increased vulnerability if hosted on the internet.

### Desktop Applications
- Installed directly on user devices, desktop applications provide robust, high-performance solutions.

**Pros**:
- Superior performance: Ideal for resource-intensive tasks (e.g., video editing, large data processing).
- Offline capabilities: Operate without an internet connection.
- Greater customization: Tailored to specific hardware and user environments.

**Cons**:
- Platform dependency: Separate versions may be needed for Windows, macOS, etc.
- Higher maintenance effort: Updates require manual installation or specialized tools.
- Limited accessibility: Typically bound to specific devices.

---

## Technology Choices

An **internal website** is accessed through a browser, often hosted on the company's intranet or securely in the cloud. A [Progressive Web Application (PWA)](https://web.dev/explore/progressive-web-apps) is a hybrid option that builds on web technologies but offers features like push notifications, installation on devices, and offline use.

#### **Pros**:
- **Cross-Platform Access**:
  - Works seamlessly on any device with a browser, including desktops, tablets, and mobile phones.
- **Ease of Deployment**:
  - Updates are rolled out centrally on the server, eliminating the need for individual client updates.
- **Scalable and Cost-Effective**:
  - A single codebase serves all platforms, reducing development and maintenance costs.
- **Offline Capabilities (with PWAs)**:
  - PWAs store data locally and work offline, ensuring continuity even during network interruptions.

#### **Cons**:
- **Limited Hardware Access**:
  - Internal websites and PWAs cannot fully leverage device-specific features or hardware.
- **Performance Constraints**:
  - Complex, resource-intensive tasks may not perform as efficiently as in native desktop apps.
- **Security Challenges**:
  - If hosted in the cloud or exposed to external networks, ensuring airtight security requires constant vigilance.
- **Apple**:
  - Apple have made it hard to adopt PWAs on iOS, it is possible but not easy.


#### **Use Case Example**:
An internal website for server monitoring that offers real-time dashboards, configuration management, and basic offline capabilities (via a PWA) would enable admins to work from any device.

---

### 2. Desktop Applications (via Electron)

Desktop applications built with [Electron](https://www.electronjs.org/) use web technologies like HTML, CSS, and JavaScript to deliver cross-platform apps for Windows, macOS, and Linux. 

#### **Pros**:
- **Cross-Platform Support**:
  - One development effort creates apps for multiple operating systems.
- **Desktop-Level Functionality**:
  - Better access to system resources and features, such as file systems and native menus.
- **Developer Familiarity**:
  - Leveraging web development skills makes this an attractive option for teams experienced with web technologies.

#### **Cons**:
- **Heavy Resource Usage**:
  - Electron apps can be memory-intensive compared to native solutions.
- **Performance Limitations**:
  - Performance may lag behind apps built specifically for a platform.
- **Large Application Size**:
  - The bundled Chromium runtime adds significant weight to applications.

#### **Use Case Example**:
A cross-platform admin tool for managing user accounts, automating workflows, and generating reports, with a desktop app's richer interface and local processing capabilities.

---

### 3. Native Desktop Applications

Native desktop apps are developed using platform-specific tools and languages, such as [.NET MAUI or WinUI](https://dotnet.microsoft.com/en-us/apps/desktop), [Swift](https://developer.apple.com/swift/) for macOS, or [Qt](https://www.qt.io/product/framework) for cross-platform solutions. These apps are tailored for a specific operating system and offer optimal performance.

#### **Pros**:
- **Maximum Performance**:
  - Fully optimized for the target platform, making them ideal for resource-heavy tasks like database indexing or system analytics.
- **Full Hardware Access**:
  - Can interact directly with hardware and platform-specific features, such as system-level APIs or advanced graphics processing.
- **Offline Functionality**:
  - Operates without relying on an internet connection, ensuring availability in secure environments.

#### **Cons**:
- **High Development Costs**:
  - Requires separate development efforts for each platform, increasing costs and complexity.
- **Longer Time-to-Market**:
  - Building and maintaining multiple versions slows the release process.
- **Complex Updates**:
  - Updates must be distributed and installed manually or through custom solutions.

#### **Use Case Example**:
A native Windows-based tool for managing enterprise databases, including advanced query optimization and hardware diagnostics, with high reliability and speed.

---

## Choosing the Right Technology

### Key Considerations:
- **Accessibility**: For tools used across multiple devices, an internal website or PWA is ideal.
- **Performance**: If the tool requires heavy computation or interacts with hardware extensively, a native or Electron-based desktop app is preferable.
- **Cost and Speed**: Internal websites and PWAs offer faster, cost-effective development compared to native apps.

### Recommendation Matrix:

| **Requirement**             | **Internal Website (PWA)** | **Electron Desktop App** | **Native Desktop App**  |
|------------------------------|----------------------------|---------------------------|--------------------------|
| Cross-Platform Support       | High                      | High                     | Low                     |
| Performance                  | Moderate                  | Moderate                 | High                    |
| Offline Functionality        | Moderate (PWA needed)     | High                     | High                    |
| Development Cost             | Low                       | Moderate                 | High                    |

---

## Conclusion

For application administration tools:
- An **internal website or PWA** is best when accessibility, ease of deployment, and cost-efficiency are priorities.
- An **Electron-based desktop app** strikes a balance between cross-platform compatibility and desktop-like functionality.
- A **native desktop app** is ideal for high-performance, hardware-intensive tasks or offline-first environments.

Carefully aligning your choice with your business requirements ensures the tool will serve as a valuable asset in managing and optimizing your operations.