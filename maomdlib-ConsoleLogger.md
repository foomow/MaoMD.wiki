

# [ConsoleLogger](maomdlib-ConsoleLogger.md) Class

Namespace: [maomdlib](//maomdlib/maomdlib-home.md)

Tags:  `TypeDefinition` `Class` `Public` `AutoLayout` `AnsiClass` `SecurityCritical` `Visible`

Inheritance: System.Object -> [maomdlib.ConsoleLogger](maomdlib-ConsoleLogger.md)

Usage: 

## `public class ConsoleLogger :ILogger, IDisposable`

Summary: 

> a logger for console

## Constructors:

### ConsoleLogger ( [LogLevel](maomdlib-LogLevel.md) minLogLevel = Trace ); 

Summary: 

> constructor

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| minLogLevel | [LogLevel](maomdlib-LogLevel.md) | the minimize level for logging |

---

## Fields:

### private readonly Queue< [MESSAGE](maomdlib-ConsoleLogger-MESSAGE.md) > _messagePool

Summary: 

> message queue

---

### private Boolean _exit

Summary: 

> exit trigger

---

### private Thread _logThread

Summary: 

> the thread for logging

---

### private [LogLevel](maomdlib-LogLevel.md) _minLogLevel

Summary: 

> the minimize level for logging

---

### private Boolean disposedValue

Summary: 

> To detect redundant calls

---

## Properties:

### [LogLevel](maomdlib-LogLevel.md) MinLogLevel{ get; set; }

Summary: 

> the minimize level for logging

---

## Methods:

### private Void LogProcess (  ); 

Summary: 

> the thread for logging

Returns: 

---

### public virtual final Void Critical ( String format,Object[] args ); 

Summary: 

> log logic for critical

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual final Void Debug ( String format,Object[] args ); 

Summary: 

> log logic for Debug

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual final Void Error ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual final Void Information ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual final Void Trace ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual final Void Warning ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### private Void AddLog ( [LogLevel](maomdlib-LogLevel.md) level,String msg ); 

Summary: 

> add log to queue

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| level | [LogLevel](maomdlib-LogLevel.md) | the level |
| msg | String | message |

Returns: 

---

### protected virtual Void Dispose ( Boolean disposing ); 

Summary: 

> dispose method

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| disposing | Boolean | redundant detector |

Returns: 

---

### private virtual final Void System.IDisposable.Dispose (  ); 

Returns: 

---