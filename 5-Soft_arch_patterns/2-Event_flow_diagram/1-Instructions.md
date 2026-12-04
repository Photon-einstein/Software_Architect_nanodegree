# Visualizing Data Movement (Event Flow Diagram)

## Context

While Part 1 focused on a synchronous user request, many critical processes
in a large system are asynchronous. In particular, interfacing with real-world
mechanisms can often take some time. As a result we also want to consider an
event-driven system for doing this. Let's look at how we can model event-driven
systems.

## Scenario to Diagram

An occupancy sensor detects an estimated number of people within a room at a
given time. The HVAC system is configured to automatically adjust lighting
and air conditioning targets within rooms covered by occupancy sensors for
the comfort of the staff using the room. It also is configured to log the
occupancy over time to better assess the usage of rooms.

## Your Task

Create a Flowchart or Data Flow Diagram that illustrates the asynchronous
journey of this data packet through the system.

## Your diagram should include the following components:

- Occupancy Sensor: The external device that originates the data.
- Device Ingestion Service: The service responsible for receiving raw data from devices.
- Event Bus: The central message broker that decouples services.
- Central Controller: The core service that, among other things:
  Consumes, validates, and transforms the data;
  Adjusts lighting and A/C targets according to preconfigured values for given numbers
  of occupants;
  Writes historical records out to storage.
- Time-Series Database: The specialized database where the final, processed data is stored.

The diagram should clearly show the path of the data from its origin to its final
destination, highlighting the asynchronous handoffs between services.

## Instructions

You can create this diagram using any tool you prefer, such as draw.io
(or another graphical editor), Mermaid, or D2.

## Support information

[Mermaid diagram syntax](https://mermaid.js.org/intro/syntax-reference?utm_source=chatgpt.com)

[Flowcharts - Basic Syntax](https://mermaid.js.org/syntax/flowchart.html?utm_source=chatgpt.com)
