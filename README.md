erDiagram
    SETS ||--o{ CARDS : "has"
    DECKS ||--o{ DECK_CARDS : "contains"
    CARDS ||--o{ DECK_CARDS : "included in"

    SETS {
        varchar id PK
        varchar name
        int release_year
    }

    CARDS {
        varchar id PK
        varchar name
        varchar rarity
        varchar card_type
        varchar set_id FK
    }

    DECKS {
        int id PK
        varchar name UNIQUE
        varchar description
        timestamp created_at
    }

    DECK_CARDS {
        int deck_id PK, FK
        varchar card_id PK, FK
        int quantity
    }
