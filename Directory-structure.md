## Structure 

```
api
  handlers
classes
  SmartFactory
    Interfaces
    DatabaseWorkers
      config
docs
examples
includes
  SmartFactory
localization
logs
xmlapi
  handlers
```

## Detailed description

### api
This directory contains the processor index.php of the API requests and the directory handlers where the user can implement his handlers of the API requests.

### api/handlers
This directory contains the files where the user implements his handlers of the API requests.

### classes
This is the root directory for all classes and interfaces. The class loader is implemented based on PSR4 approach. You have no need to add additional class loader function for your classes.

### classes/SmartFactory
This directory contains the core classes and interfaces of the framework SmartFactory.

### classes/SmartFactory/Interfaces
This directory contains the core interfaces of the framework SmartFactory.

### classes/SmartFactory/DatabaseWorkers
This directory contains the core classes of the framework SmartFactory for working with databases.
