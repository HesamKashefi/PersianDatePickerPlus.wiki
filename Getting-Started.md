
## How to use

First, install this package:

```ps
Install-Package PersianDateControlsPlus
```

Add this code at the top of your App.xaml:
```xaml
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="pack://application:,,,/PersianDateControlsPlus;component/Themes/PersianDateControlsPlus.Defaults.xaml" />
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
```


Then add this code at the top of your Xaml:

```xaml
xmlns:PersianDateControlsPlus="clr-namespace:PersianDateControlsPlus;assembly=PersianDateControlsPlus"
```

then paste

```xaml
<PersianDateControlsPlus:PersianDatePicker />
```

Whereever you wanted to use persian calender.

### Bind to the SelectedDate

```xaml
<PersianDateControlsPlus:PersianDatePicker SelectedDate="{Binding SelectedDate}" />
```

