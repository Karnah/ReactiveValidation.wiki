## Step 1. Install package

```Install-Package ReactiveValidation.Wpf```


## Step 2. Inherit your validatable class from ```ValidatableObject```
``` c#
using ReactiveValidation;

public class YourViewModel : ValidatableObject
{ ... }
```

You also can use your base class, but you should inherit it from ```IValidatableObject```. You can read about it [here](https://github.com/Karnah/ReactiveValidation/wiki/Inheriting-your-class-from-IValidatableObject).


## Step 3. Specify validation rules and build validator
Create ```ValidationBuilder<>``` to begin creating validation rules. After all rules are specified, call ```Build(this)``` and set result to ```Validator``` property.
``` c#
public class YourViewModel : ValidatableObject
{
    public BaseSampleViewModel()
    {
        Validator = GetValidator();
    }

    private IObjectValidator GetValidator()
    {
        var builder = new ValidationBuilder<YourViewModel>();

        builder.RuleFor(vm => vm.Name)
            .NotEmpty()
            .MaxLength(16)
            .NotEqual("foo");

        builder.RuleFor(vm => vm.Surname)
            .Equal("foo");

        builder.RuleFor(vm => vm.PhoneNumber)
            .NotEmpty()
            .Matches(@"^\d{9,12}$");
            
        return builder.Build(this);
    }

    // Properties with realization INotifyPropertyChanged goes here.
}
```

If you want to specify rules in separate class, read about [separate validation classes and validator factory](https://github.com/Karnah/ReactiveValidation/wiki/Separate-validation-classes-and-validator-factory).


## Step 4. Configure your ```View```
Bind your ```View``` and ```ViewModel```:
``` c#
public partial class YourView : UserControl
{
    public YourView()
    {
        DataContext = new YourViewModel();
        InitializeComponent();
    }
}
```
At ```YourView.xaml``` surraund all content with ```AdornerDecorator``` and bind your properties inside it:
``` xaml
<AdornerDecorator>
    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
            <RowDefinition Height="Auto" />
        </Grid.RowDefinitions>

        <Grid.ColumnDefinitions>
            <ColumnDefinition Width="Auto" />
            <ColumnDefinition />
            <ColumnDefinition Width="Auto" />
        </Grid.ColumnDefinitions>

        <TextBlock Grid.Row="0" Grid.Column="0" Margin="3" Text="Name: " />
        <TextBox Grid.Row="0" Grid.Column="1"
                 Text="{Binding Name, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
        <TextBlock Grid.Row="0" Grid.Column="2" Margin="3" MaxWidth="150" TextWrapping="Wrap"
                   Text="Name not empty, not equal 'foo' and max length is 16" />


        <TextBlock Grid.Row="1" Grid.Column="0" Margin="3" Text="Surname: " />
        <TextBox Grid.Row="1" Grid.Column="1"
                 Text="{Binding Surname, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
        <TextBlock Grid.Row="1" Grid.Column="2" Margin="3" MaxWidth="150" TextWrapping="Wrap"
                   Text="Surname should be equal 'foo'" />


        <TextBlock Grid.Row="2" Grid.Column="0" Margin="3" Text="Phone number: " />
        <TextBox Grid.Row="2" Grid.Column="1"
                 Text="{Binding PhoneNumber, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}" />
        <TextBlock Grid.Row="2" Grid.Column="2" Margin="3" MaxWidth="150" TextWrapping="Wrap"
                   Text="Phone number required and allow from 9 to 12 digits" />
    </Grid>
</AdornerDecorator>
```

## Result
All properties are invalid:

![image](https://user-images.githubusercontent.com/6525732/179402621-8c9211af-56d0-4257-9474-e23482bb3de8.png)

All properties are valid:

![image](https://user-images.githubusercontent.com/6525732/179402670-91711f2e-2fa5-419a-9d84-bf3ad87f7afa.png)

If you use the default WPF theme, you can see that ```ErrorTemplate``` doesn't display messages. You can use another template from this library ([describing here](https://github.com/Karnah/ReactiveValidation/wiki/WPF.-Error-templates)):

![image](https://user-images.githubusercontent.com/6525732/179402893-5f1afad0-84d5-4f1f-a6d0-b3eb6ce324a8.png)


## Samples
You also can check project with samples of using ReactiveValidation. Project located [here](https://github.com/Karnah/ReactiveValidation/tree/master/src/ReactiveValidation.Wpf.Samples).