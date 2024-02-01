# Grafyk Documentation

Grafyk is a lightweight Go library for creating ASCII art graphs. It provides simple and efficient functionalities for creating progress bars and charts. This documentation covers the main features and usage of Grafyk.

## Table of Contents
1. [Installation](#installation)
2. [Creating a Grafyk Instance](#creating-a-grafyk-instance)
3. [Progress Bars](#progress-bars)
    - [Creating a Progress Bar](#creating-a-progress-bar)
    - [Editing a Progress Bar](#editing-a-progress-bar)
4. [Charts](#charts)
    - [Creating a Chart from TOML](#creating-a-chart-from-toml)
5. [Displaying Elements](#displaying-elements)
6. [Removing Elements](#removing-elements)

## Installation

Install Grafyk using the `go get` command:

```bash
go get github.com/simplyYan/grafyk
```

Import the library in your Go code:

```go
import "github.com/simplyYan/grafyk"
```

## Creating a Grafyk Instance

To get started, create a new instance of Grafyk:

```go
gra := grafyk.New()
```

## Progress Bars

### Creating a Progress Bar

Use the `Progress` function to create a progress bar. Provide a unique ID, initial value, and maximum value:

```go
gra.Progress("myProgress", 0.453, 1.000)
```

### Editing a Progress Bar

Use the `ProgressEdit` function to edit an existing progress bar by ID. Provide the ID and the new value:

```go
gra.ProgressEdit("myProgress", 0.800)
```

## Charts

### Creating a Chart from TOML

Create a chart based on information from a TOML file using the `Graphic` function. Provide a unique ID and the filename of the TOML file:

```go
gra.Graphic("mainGraph", "graphicInfo.toml")
```

The TOML file should contain information in the following format:

```toml
[CategoryA]
value = 25.0

[CategoryB]
value = 50.0

[CategoryC]
value = 75.0
```

## Displaying Elements

Use the `Echo` function to display elements in the terminal. Provide a map with the IDs of the elements to be displayed:

```go
elements := map[string]bool{
	"myProgress": true,
	"mainGraph":   true,
}
gra.Echo(elements)
```

## Removing Elements

To remove an element from the display, use the `Destroy` function with the ID of the element:

```go
gra.Destroy("myProgress")
```

This concludes the documentation for Grafyk. For more detailed information, refer to the code examples and comments in the library's source code. Feel free to contribute, open issues, or suggest improvements to enhance Grafyk.