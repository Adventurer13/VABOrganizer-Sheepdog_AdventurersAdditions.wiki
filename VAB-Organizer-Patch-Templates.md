The VAB Organizer patch templates I use when making patches.

## Adding parts to subcategories: 

    // Config for [mod name] Parts

    /// Aero
    ///--------------
    @PART[]:NEEDS[]
    {
        %VABORGANIZER
        {
            %organizerSubcategory = 
        }
    }

    /// Cargo
    /// -------------

    /// Command
    /// -------------

    /// Communication
    /// -------------

    /// Control
    /// -------------

    /// Coupling
    /// -------------

    /// Electrical
    /// -------------

    /// Engines
    /// -------------

    /// Fuel
    /// -------------

    /// Ground
    /// -------------

    /// Payload
    /// -------------

    /// Robotics
    /// -------------

    /// Science
    /// -------------

    /// Structural
    /// -------------

    /// Thermal
    /// -------------

    /// Utility
    /// -------------
    

## Adding subcategories:

    // Additional subcategories for [mod name] parts
    
    // Used by [mod name]
    ORGANIZERSUBCATEGORY:NEEDS[]
    {
        // for [used for]
        name = 
        Label = #LOC_[Your mod]_Subcategory_    // 
        Priority = 
        CategoryPriority = 
    }


## Adding bulkhead tags:

    // Additional bulkhead tags for [mod name]
    /// Cylinders
    ORGANIZERBULKHEAD:NEEDS[]
    {
        name = 
        Size = 
        Label = #LOC_[Your mod]_Bulkhead_    // 
        Color = %R, %G, %B
    }
    /// Weird
