For the C#, code the goal is to be clear and concise. "Thing" is not a proper name for a variable in any context; try to be specific, especially with public functions and variables

Conventions

    const int BASE_HEALTH; // constants in caps

    public GameObject baseProjectile; // snakeCase for public variables

    private int _currentHealth; // start private class variables with an underscore for clarity
    public int CurrentHealth // use CamelCase for public accessors
    { 
        get { return _currentHealth; }
        private set { _currentHealth = value; }
    }

    public DoAction() 
    { 
     // and ALL function names
    }

    enum EnemyType 
    { // and pretty much every data type
        Light,
        Medium,
        Heavy
    }