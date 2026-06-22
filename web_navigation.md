```mermaid
flowchart TD
    A([Start]) --> B
    B{nav} --> C[Home]
    B --> G[Events]

    B --> H[Information]
    H --> I[One Provider] & J[Another Provider] & K[Another Provider]

    B --> O[Organiser portal]
    O --> V[Manage existing bookings] & P[[List event]] & T[View registrees]

    V --> W[Update info]
    W --> X[Change Title] & Y[Change Desc.] & Z[Delete]

    T --> U[[Cancel individual bookings]]

    G --> Q[Manage registered events]
    Q --> R[[Cancel Booking]] & S[[View placement in waiting list]]

    G --> L{Events}
    L --> M[[Book Placement]] & N[View info. about event]
    



    B --> D[Account]
    D --> AA{Is user signed in?}
    AA --> |False| AB{Options}
    AB --> E[Sign Up] & F[Login]

    AA --> |True| AC{Options} 
    AC --> AD[Manage Account] & AE[[Sign Out]]

    AD --> AF[[Change Details]]

```