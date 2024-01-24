![CMPSC 201: Course Banner](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox-student/assets/1552764/6c2345b8-f3b7-42bd-8e7d-eda788c4d331)

# `CMPSC 201`: Programming Languages

These resources assume completion of setup steps described in the [Getting Started](Getting-Started) guide. The processes below require the Maven build platform.

## Lifecycle Steps

The [Maven for Java](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-maven) VSCode extension provides the `Maven` window in the following screen capture:

![image](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox-student/assets/1552764/3dd7a1aa-c603-42bf-918c-092ae3f02165)

For our work, we're only concerned with `3` steps:

|Lifecycle step |Purpose |
|:--------------|:-------|
|`clean`        |Removes previously-compiled files |
|`compile`      |Recompiles all files (including tests) |
|`test`         |Runs tests on your application (the our grader uses this |

### Just Executing a Program

The above steps provide proof that the application does what the course _expects of it_. However, it's often helpful to run the application independent of the `test` lifecycle step to find out if it's doing what _you_ expect of it. To do this, we need to set a `Favorite`. To do so:

- Locate the `Favorites` section of the `Maven` extension window.
- Click the `+` in the upper right corner of the `Maven` section title

![image](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox-student/assets/1552764/1cc74a76-4486-49bf-bb76-95fd2c2ef5a4)

- This opens the VSCode Command Palette; in the text box, enter `exec:java`
- Press `Enter`

![image](https://github.com/allegheny-college-cmpsc-201-spring-2024/lox-student/assets/1552764/c6e96417-449c-471a-b64b-6d34e1b34d68)

The above steps add a "playable" execution step to your workflow and allow you to run the program without testing it to verify/debug functionality.
