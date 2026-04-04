# BaseValueDescriptor.Value

Property in [BaseValueDescriptor\<V\>](./expressxr.interaction.valuerangeinteractable.basevaluedescriptor.md)

## Summary


Property for getting and setting the value. If you do *not* need to add custom attributes (like [Range(..)]) to your value field,
you can use  <code>BaseValueDescriptor</code> , which has the property already set up.
Otherwise you'll need to implement it yourself, making sure to call the same functions as in  <code>BaseValueDescriptor</code> ,
to ensure a correct behavior.


```csharp
public override V Value { get; set; }
```

