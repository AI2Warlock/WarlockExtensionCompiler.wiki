# How to Migrate (Part 2)

You need to copy some things when you are successfully done migrating, head to your src folder, packages (2/3/4 folders), then go to Java file.

# What to copy?

Copy these, you can edit them later:

<pre><code>
@DesignerComponent(      
        version        = 1,      
        description    = "",      
        category       = ComponentCategory.EXTENSION,      
        nonVisible     = true,      
        iconName       = "aiwebres/icon.png"  
)    

@SimpleObject(external = true)    

// Libraries    
@UsesLibraries(libraries = "")    

// Permissions    
@UsesPermissions(permissionNames = "")
</code></pre>


