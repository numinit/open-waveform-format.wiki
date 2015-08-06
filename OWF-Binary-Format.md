# Rationale

The OWF binary format is designed to be smaller and less resource-intensive than the JSON format. It is also extremely well-suited to pub-sub usecases where a client only cares about messages from a set of channels: the client can skip unpacking channels it doesn't need to worry about.

# Transport layer

HTTP can be used as a transport layer. However, it is also easy to create clients that can process OWF data on raw TCP/UDP sockets.

## MIME Type

`application/x-owf+binary`

# Primitive types

|Type|Description|
|:---|:----------|
|`u{8,16,32,64}`|Unsigned integer|
|`s{8,16,32,64}`|Signed integer|
|`f64`|IEEE 754 double-precision floating-point|

**All types are big-endian (network byte order).** No exceptions. The entire packet is 4-byte aligned.

# Layout (OWF v1)

The following document describes the layout of an OWF v1 packet. **Note that these structures are NOT valid C. They are "C-like."**

If a length is zero, that indicates that there is no more data of a given type after it.

## Header (`owf_header_t`)

This is the header for an OWF packet.

```c
typedef struct owf_header {
    u32 magic;
    u32 length;
    owf_channel_t channels[];
} owf_header_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`u32`|`magic`|32-bit magic value (`0x4f574631`: in big endian, this is ASCII `OWF1` for OWF v1.|
|`u32`|`length`|Total length of the packet, excluding the magic and this length field. This is the length of the remainder of the packet, so the total packet length is this length plus 8 bytes.|
|`owf_channel_t[]`|`channels`|Variable number of channels.|

## Channel (`owf_channel_t`)

A channel contains relevant data about a particular data source (patient, bed, etc). [Channels contain an ID and many namespaces.](https://github.com/medicalinformaticscorp/open-waveform-format/wiki/OWF-JSON-Format#channel-objects)

```c
typedef struct owf_channel {
    u32 length;
    owf_string_t id;
    owf_namespace_t namespaces[];
} owf_channel_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`u32`|`length`|Total length in bytes of this channel's data, excluding the length field. Offset the start of the channel by `length` bytes to point to the next channel.|
|`owf_string_t`|`id`|The channel ID. **Note:** `owf_string_t` is variable-length. Offset by its `length` field to get the next element in the struct.|
|`owf_namespace_t[]`|`namespaces`|Variable number of namespaces.|

## Namespace (`owf_namespace_t`)

A namespace object for a channel corresponds to a single data acquisition device. This object contains a namespace ID, a starting time, and a duration. [Namespaces contain many signals and events.](https://github.com/medicalinformaticscorp/open-waveform-format/wiki/OWF-JSON-Format#namespace-objects)

```c
typedef struct owf_namespace {
    u32 length;
    owf_time_t t0, dt;
    owf_string_t id;

    u32 signals_length;
    owf_signal_t signals[];

    u32 events_length;
    owf_event_t events[];

    u32 alarms_length;
    owf_alarm_t alarms[];
} owf_namespace_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`u32`|`length`|Total length in bytes of this namespace's data, excluding the length field. Offset the start of the namespace by `length` bytes to point to the next namespace.|
|`owf_time_t`|`t0`|The UNIX epoch timestamp at which this waveform started, in 100ns intervals. Sample code for creating a suitable timestamp is provided below.|
|`owf_time_t`|`dt`|The duration that this namespace covers, with 100ns precision. This namespace's signals' samples are assumed to be uniformly distributed in the open interval [`time`, `time + duration`).|
|`owf_string_t`|`id`|The namespace ID. **Note:** `owf_string_t` is variable-length. Offset by its `length` field to get the next element in the struct.|
|`u32`|`signals_length`|Total length in bytes of the data in `signals`, excluding this length.|
|`owf_signal_t[]`|`signals`|Variable number of signals.|
|`u32`|`events_length`|Total length in bytes of the data in `events`, excluding this length.|
|`owf_event_t[]`|`events`|Variable number of events.|
|`u32`|`alarms_length`|Total length in bytes of the data in `alarms`, excluding this length.|
|`owf_alarm_t[]`|`alarms`|Variable number of alarms.|

## Signal (`owf_signal_t`)

Signal objects represent **periodic wave data**, and [correspond to a signal ID, unit of measure, and array of scalar signals](https://github.com/medicalinformaticscorp/open-waveform-format/wiki/OWF-JSON-Format#signal-objects).

Units of measure are as defined by [The Unified Code For Units Of Measure](http://unitsofmeasure.org/ucum.html#section-Base-Units).

Samples are 64-bit floating point numbers, including the full range of `NaN`, `Infinity`, and `-Infinity` values. Interpretation of these values should be performed based on the unit.

```c
typedef struct owf_signal {
    owf_string_t id;
    owf_string_t unit;
    
    u32 sample_length;
    f64 samples[];
} owf_signal_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`owf_string_t`|`id`|A string identifier for this signal. **Note:** `owf_string_t` is variable-length. Offset by its `length` field to get the next element in the struct.|
|`owf_string_t`|`unit`|A string identifier for this signal's unit. Units of measure are as defined by [The Unified Code For Units Of Measure](http://unitsofmeasure.org/ucum.html#section-Base-Units). **Note:** `owf_string_t` is variable-length. Offset by its `length` field to get the next element in the struct.|
|`u32`|`sample_length`|The length in bytes of `samples`, excluding this length.|
|`f64[]`|`samples`|The sample data.|

## Event (`owf_event_t`)

Event objects represent **one-shot event data**. Events happen and are done, as opposed to waveforms, which contain many samples happening over an open interval.

```c
typedef struct owf_event {
    owf_time_t t0;
    owf_str_t message;
} owf_event_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`owf_time_t`|`t0`|The UNIX epoch timestamp at which this event happened, in 100ns intervals. Sample code for creating a suitable timestamp is provided below.|
|`owf_string_t`|`message`|A description of the event that can be interpreted by the application. **Note:** `owf_string_t` is variable-length.|

## Alarm (`owf_alarm_t`)

Alarm objects represent **alarm data containing a duration**. Alarms are ongoing events, and carry information about the duration of the alarm, as well as the alarm level.

```c
typedef struct owf_alarm {
    owf_time_tt0, dt;
    u8 level, volume, _reserved_0, _reserved_1;
    owf_str_t type, message;
} owf_alarm_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`owf_time_t`|`t0`|The UNIX epoch timestamp at which this alarm happened, in 100ns intervals. Sample code for creating a suitable timestamp is provided below.|
|`owf_time_t`|`dt`|The duration for which this alarm has been ongoing, with 100ns precision.|
|`u8`|`level`|The level of the alarm. Levels are user-defined.|
|`u8`|`volume`|The volume (or "loudness") of the alarm. Volumes are user-defined.|
|`u8`|`_reserved_1`|Reserved to pad this field to 32 bits. Set to zero.|
|`u8`|`_reserved_2`|Reserved to pad this field to 32 bits. Set to zero.|
|`owf_string_t`|`type`|The type of the alarm, which can be interpreted by the application. **Note:** `owf_string_t` is variable-length.|
|`owf_string_t`|`message`|The message of the alarm, which can be interpreted by the application. **Note:** `owf_string_t` is variable-length.|

## String (`owf_string_t`)

```c
typedef struct owf_str {
    u32 length;
    u8  bytes[];
} owf_str_t;
```

|Type|Field|Description|
|:---|:----|:----------|
|`u32`|`length`|Total length in bytes of this `owf_str_t`, excluding the `length` field. MUST be a multiple of 4 bytes, since OWF packets are 4-byte aligned. Includes any null-terminators that have been added.|
|`u8[]`|`bytes`|A variable number of bytes for the string's contents. Null-terminated. **Since the total length of an `owf_string_t` MUST be a multiple of 4 bytes, each string's `bytes` field must be padded with null bytes to the next greatest multiple of 4 bytes.**|

### Null termination

If the string is 0 bytes long, add 0 null bytes after the string.

Otherwise, add `4 - (strlen(s) % 4)` null bytes after the string to pad it to a 4-byte boundary:

|strlen(s) % 4|number of null bytes|
|:------------|:-------------------|
|0|4|
|1|3|
|2|2|
|3|1|

Note that the last byte of the last 4-byte word of each string will never contain data, and should always be set to 0. If this is not the case, the decoder should signal an error condition.

## Time (`owf_time_t`)

Our timestamps are ALL **signed** 64-bit integers (`s64`), at 100ns resolution. To convert one of these timestamps to epoch seconds, divide by `10^7`.

### Example

If the seconds of the UNIX timestamp (`tv_sec`) are `SSSSSSSSSS` and the nanoseconds (`tv_nsec`) are `NNNNNNN00`, the following hold:

|Expression|Value|
|:---------|:----|
|`tv_sec`|`SSSSSSSSSS`|
|`tv_sec * 10000000`|`SSSSSSSSSS0000000`|
|`tv_nsec`|`NNNNNNN00`|
|`tv_nsec / 100`|`NNNNNNN`|
|`owf_time_t (tv_sec * 10000000 + tv_nsec / 100)`|`SSSSSSSSSSNNNNNNN`|

See below for C source that can be used to generate a timestamp of this format.

# Appendix

## Creating a 100ns resolution timestamp

This C source creates a 100ns resolution timestamp, with the least significant digit truncated to the nearest multiple of 100ns.

```c
/* On POSIX systems... */
#include <stdint.h>
#include <stdlib.h>
#include <time.h>

owf_time_t owf_time_now_posix() {
    struct timespec ts;
    clock_gettime(CLOCK_REALTIME, &ts);
    return ts.tv_sec * 10000000LL + ts.tv_nsec / 100LL;
}

/* On Mac OS... */
#include <CoreServices/CoreServices.h>
#include <mach/mach.h>
#include <mach/clock.h>

owf_time_t owf_time_now_macos() {
    clock_serv_t cclock;
    mach_timespec_t mts;
    host_get_clock_service(mach_host_self(), CALENDAR_CLOCK, &cclock);
    clock_get_time(cclock, &mts);
    mach_port_deallocate(mach_task_self(), cclock);

    return mts.tv_sec * 10000000LL + mts.tv_nsec / 100LL;
}

/* On Windows systems... */
#define WIN32_LEAN_AND_MEAN
#include <windows.h>
#include <stdint.h>

owf_time_t owf_time_now_windows() {
    SYSTEMTIME now = {0}, epoch = {0};
    FILETIME now_ft = {0}, epoch_ft = {0};
    ULARGE_INTEGER now_uint64, epoch_uint64 = {0};

    /* calculate the Unix epoch offset */
    epoch.wDay = 1;
    epoch.wDayOfWeek = 0;
    epoch.wHour = 0;
    epoch.wMilliseconds = 0;
    epoch.wMinute = 0;
    epoch.wMonth = 1;
    epoch.wSecond = 0;
    epoch.wYear = 1970;

    SystemTimeToFileTime(&epoch, &epoch_ft);
    epoch_uint64.HighPart = epoch_ft.dwHighDateTime;
    epoch_uint64.LowPart = epoch_ft.dwLowDateTime;

    /* get current time */
    GetSystemTime(&now);
    SystemTimeToFileTime(&now, &now_ft);
    now_uint64.HighPart = now_ft.dwHighDateTime;
    now_uint64.LowPart = now_ft.dwLowDateTime;

    /* offset the current time to compensate for epoch */
    return ((owf_time_t)now_uint64.QuadPart) - ((owf_time_t)epoch_uint64.QuadPart);
}
```

## `file(1)` magic definition

```
#------------------------------------------------------------------------------
# owf:  file(1) magic for the Open Waveform Format
# URL:  https://github.com/medicalinformaticscorp/open-waveform-format
# From: Morgan Jones <morgan@medicalinformaticscorp.com>

0	string	OWF1	Open Waveform Format version 1,
>4	ubelong	x	%d bytes
```