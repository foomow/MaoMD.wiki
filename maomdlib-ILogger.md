

# [ILogger](maomdlib-ILogger.md) Interface

Namespace: [maomdlib](//maomdlib/maomdlib-home.md)

Tags:  `Interface` `TypeDefinition` `Abstract` `Public` `AutoLayout` `AnsiClass` `SecurityCritical` `Visible`

Inheritance: 

Usage: 

## `public interface ILogger :IDisposable`

Summary: 

> the interface of logger

## Properties:

### [LogLevel](maomdlib-LogLevel.md) MinLogLevel{ get; set; }

Summary: 

> the minimize level to log

---

## Methods:

### public virtual abstract Void Trace ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual abstract Void Debug ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual abstract Void Information ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual abstract Void Warning ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual abstract Void Error ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---

### public virtual abstract Void Critical ( String format,Object[] args ); 

Summary: 

> log logic for this log level

Parameters:

| Name | Type | Summary |
| --- | --- | --- |
| format | String | format |
| args | Object[] | args |

Returns: 

---