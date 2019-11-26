# Jun

> Package [jun](https://github.com/d3v4s/jun/tree/master/jun/src/jun)  
> File [Jun.java](https://github.com/d3v4s/jun/tree/master/jun/src/jun/Jun.java)

Jun is the class with which you can run a single instance of the application.  
This class implements the singleton pattern, so to get the Jun instance you need to use the `getInstance()` method.
> Example: `Jun.getInstance()`.

View the [examples](https://github.com/d3v4s/jun/tree/master/jun/examples/jun)

## Methods

* [void tryLock(String path)](#void-trylockstring-path)
* [void unlock(String path)](#void-unlockstring-path)
* [void forceLock(String path)](#void-forcelockstring-path)
* [void tryLock()](#void-trylock)
* [void unlock()](#void-unlock)
* [void forceLock()](#void-forcelock)

***

#### `void tryLock(String path)`
> `throws IOException, ApplicationException, SystemException`

This method try to lock the instance. It search in the path of the file passed at the input, to check that there is no other instance running.  
Use this at the start of your application.

**Parameters:**
* **path**, path to the lock file

**Exceptions:**
* **IOException**, exception raised if an I/O error is returned while working on the file
* **ApplicationException**, exception raised if an instance of the application is already running
* **SystemException**, exception raised if the searching for the pid return an error

> Example:
> ```java
> try {
>	Jun.getInstance().tryLock("file.lock");
> } catch (ApplicationException e) {
>	System.out.println("This application is already running.");
>	System.exit(-1);
> }
> ```

***

#### `void unlock(String path)`

This method unlock the file, and allows the execution of a new instance.  
Use this method in the final part of the main code.

**Parameters:**
* **path**, path to the lock file to be unlocked

> Example:
> ```java
> Jun.getInstance().unlock("file.lock");
> ```

***

#### `void forceLock(String path)`
> `throws IOException, FileLockException`

This method force the lock on the file.

**Parameters:**
* **path**, path to the lock file to be forced

**Exceptions:**
* **IOException**, exception raised if an I/O error is returned while working on the file
* **FileLockException**, exception raised if an error is returned while locking the file

> Example:
> ```java
> Jun.getInstance().forceLock("file.lock");
> ```

***

#### `void tryLock()`
> `throws IOException, ApplicationException, SystemException`

This method try to lock the instance. It search in the _default file_, to check that there is no other instance running.  
Use this at the start of your application.
> The _default file_ is 'single.instance.app' file in the current working directory.

**Exceptions:**
* **IOException**, exception raised if an I/O error is returned while working on the file
* **ApplicationException**, exception raised if an instance of the application is already running
* **SystemException**, exception raised if the searching for the pid return an error

> Example:
> ```java
> try {
>	Jun.getInstance().tryLock();
> } catch (ApplicationException e) {
>	System.out.println("This application is already running.");
>	System.exit(-1);
> }
> ```

***

#### `void unlock()`

This method unlock the _default file_, and allows the execution of a new instance.  
Use this method in the final part of the main code.
> The _default file_ is 'single.instance.app' file in the current working directory.

> Example:
> ```java
> Jun.getInstance().unlock();
> ```

***

#### `void forceLock()`
> `throws IOException, FileLockException`

This method force the lock on the _default file_.
> The _default file_ is 'single.instance.app' file in the current working directory.

**Exceptions:**
* **IOException**, exception raised if an I/O error is returned while working on the file
* **FileLockException**, exception raised if an error is returned while locking the file

> Example:
> ```java
> Jun.getInstance().forceLock();
> ```

***
