Sometimes you need to have one property type but after transform it to another and create validation rules for it. For example, you have `AgeString` property of type `string` which bound to `TextBox`. User can input any string valuable, but you want to be sure that it's an integer and check what it between 18 and 35.
You can do it with `Tranform` like this:
``` c#
builder
    .TransformToInt(vm => vm.AgeString)
    .NotNull().WithMessage("Age should be valid integer string")
    .Between(18, 35);
```

You also can:
- Create tranform from string to another number's types: short, ushort, int, uint, long, ulong, float, double, decimal
- Create you one transform with predicate: `Func<TObject, TProp, TPropTransformed> transformer` or `Func<TProp, TPropTransformed> transformer`
- Iherit from `ReactiveValidation.Validators.PropertyValueTransformers.IValueTransformer<in TObject, out TTo>` and create your own tranform class!

You can find all extensions [here](https://github.com/Karnah/ReactiveValidation/blob/master/src/ReactiveValidation/Extensions/TransformExtensions.cs). 
And sample realization of `IValueTransformer` - [FuncValueTransformer<TObject, TFrom, TTo>](https://github.com/Karnah/ReactiveValidation/blob/master/src/ReactiveValidation/Validators/PropertyValueTransformers/FuncValueTransformer.cs)