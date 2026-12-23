# 🛗 Lift Management System

A multithreaded elevator simulator in **plain Java**, built as a Low-Level Design (LLD) project. Three lifts serve floors 0–10 from a console menu. Each busy lift runs on its own thread, and passengers use a realistic two-step flow: call a lift from the hall, board, then choose a destination.

## ⚡ Highlights

- **One thread per busy lift:** a lift starts a worker thread when it gets a request and the thread ends when the lift goes idle.
- **Two-step call flow:** a hall call (floor + UP/DOWN) brings a lift. Destinations are asked only once its doors open at your floor, and you can add several stops.
- **SCAN scheduling:** each lift keeps a min-heap of stops above it and a max-heap of stops below it (`PriorityBlockingQueue`). It finishes its current direction before reversing.
- **Stale-stop re-bucketing:** if the lift has already passed a queued stop, the stop moves to the opposite queue instead of being skipped.
- **Doors wait for the passenger:** at a pickup the lift thread waits on `wait()` until a destination arrives via `notifyAll()`, instead of closing on a timer.
- **Nearest-lift dispatch:** `LiftService` picks the closest idle lift, or the closest lift already moving toward the passenger in their direction.
- **No dependencies:** only the standard library (`Thread`, `synchronized`, `volatile`, `java.util.concurrent`).

## 🏗️ Class Diagram

```mermaid
classDiagram
    class App {
        +main(String[] args)
    }
    class DataSeeder {
        +addNewLift(int n) void
    }
    class LiftController {
        -LiftView liftView
        -LiftService liftService
        +start() void
        -waitForBoarding(Lift, int) void
        -waitForLiftsToFinish() void
    }
    class LiftView {
        +getMenuChoice() int
        +getHallCallRequest() PassengerRequest
        +getDestinationFloors() List~Integer~
    }
    class LiftService {
        -LiftRepo repo
        +assignLift(int floor, LiftDirection dir) Lift
        +getAllLifts() List~Lift~
    }
    class LiftRepo {
        -LiftRepo instance$
        -List~Lift~ lifts
        +getInstance() LiftRepo$
        +addLift(Lift) void
    }
    class Lift {
        +int MIN_FLOOR$
        +int MAX_FLOOR$
        -volatile int currentFloor
        -volatile LiftDirection curDirection
        -volatile LiftStatus status
        -PriorityBlockingQueue~Integer~ upStops
        -PriorityBlockingQueue~Integer~ downStops
        -Object lock
        +requestPickup(int floor) void
        +requestTrip(List~Integer~ floors) void
        +cancelPendingBoarding() void
        +awaitIdle() void
        +run() void
    }
    class LiftDirection {
        <<enumeration>>
        UP
        DOWN
        NONE
    }
    class LiftStatus {
        <<enumeration>>
        IDLE
        MOVING
        OPEN
        CLOSED
    }
    class PassengerRequest {
        -int floor
        -int directionChoice
    }

    App ..> DataSeeder
    App ..> LiftController
    LiftController --> LiftView
    LiftController --> LiftService
    LiftService --> LiftRepo
    LiftRepo "1" o-- "*" Lift
    Lift ..|> Runnable
    Lift --> LiftDirection
    Lift --> LiftStatus
    LiftView ..> PassengerRequest
```

## 🔄 How a Request Works

```mermaid
sequenceDiagram
    actor P as Passenger
    participant C as LiftController
    participant S as LiftService
    participant L as Lift
    P->>C: Call from a floor and choose UP or DOWN
    C->>S: assignLift(floor, direction)
    alt No eligible lift
        S-->>C: No lift available
        C-->>P: Show message and return to menu
    else Lift assigned
        S-->>C: Nearest eligible lift
        C->>L: requestPickup(floor)
        L->>L: Start a worker if idle
        C->>C: Wait for arrival and open doors
        L->>L: Open doors and wait for destinations
        C-->>P: Ask for destination floors
        P->>C: Select one or more stops
        C->>L: requestTrip(floors)
        L->>L: Queue stops and notifyAll()
        par Console
            C-->>P: Return to menu
        and Lift worker
            L->>L: Serve stops in SCAN order
            L->>L: Go idle when both queues are empty
        end
    end
```

**Dispatch.** The service compares idle lifts with lifts heading in the requested direction that have yet to pass the pickup floor. It selects the closest eligible lift. If none qualifies, the passenger can retry from the menu.

**Boarding.** The controller checks the floor and door status every 150 ms. At pickup, the lift worker waits for destination input. Once the controller submits the stops, the console can accept another call while the lift moves.

**Timing.** Travel takes 3 seconds per floor. At a drop-off, the doors stay open for 5 seconds.

## 🚀 Running

Requires Java 11 or later.

```bash
javac -d bin $(find src -name "*.java")
java -cp bin App
```

Choose `1` to call a lift, enter your floor and direction, then your destination floor(s). While lifts are moving you can call another one. Choose `2` to exit once the lifts finish.

## 📁 Project Structure

```text
Lift-Management-System/
├── src/
│   ├── App.java                  Entry point: seeds 3 lifts and starts the menu
│   ├── DataSeeder.java
│   └── com/akshaya/liftmanagement/
│       ├── Lift.java             Lift state, SCAN queues and the worker thread
│       ├── LiftController.java   Request flow: hall call → boarding → car call
│       ├── LiftService.java      Nearest-lift assignment
│       ├── LiftRepo.java         Singleton list of lifts
│       ├── LiftView.java         Console menu and input
│       ├── PassengerRequest.java Hall call (floor + direction)
│       ├── LiftDirection.java    UP, DOWN, NONE
│       ├── LiftStatus.java       IDLE, MOVING, OPEN, CLOSED
│       └── util/ConsoleScanner.java
├── LICENSE
└── README.md
```

## 📝 License

[MIT](LICENSE)
