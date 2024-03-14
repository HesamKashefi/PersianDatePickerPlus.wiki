You can customize the buttons that show individual days by overriding them.

Notice the use of attached properties:

* `PersianDateControlsPlus:CalendarAssist.IsCurrentDay` 
* `PersianDateControlsPlus:CalendarAssist.IsSelectedDate`
* `PersianDateControlsPlus:CalendarAssist.IsOutOfSpecifiedRange`
* `PersianDateControlsPlus:CalendarAssist.IsOutOfCurrentMonth`

 that will be used to change the colors for the dates.

```xaml

    <!-- The labels that show week days (shanbe, ..., jome) -->
    <Style x:Key="PersianDateControlsPlus.WeekDayNameLableStyle"
           TargetType="Label">
        <Setter Property="HorizontalAlignment"
                Value="Stretch" />
        <Setter Property="VerticalAlignment"
                Value="Stretch" />
        <Setter Property="HorizontalContentAlignment"
                Value="Center" />
        <Setter Property="VerticalContentAlignment"
                Value="Center" />
        <Setter Property="Padding"
                Value="0" />
        <Setter Property="FontWeight"
                Value="SemiBold" />
        <Setter Property="ContentTemplate">
            <Setter.Value>
                <DataTemplate>
                    <TextBlock Style="{x:Null}"
                               Text="{Binding}" />
                </DataTemplate>
            </Setter.Value>
        </Setter>
    </Style>

    <!-- The buttons that show month days (1 - 30) or months (Farvardin, ... Esfand) or Years ( 1403 ) -->
    <Style x:Key="PersianDateControlsPlus.CalendarDayMonthYearStyle"
           TargetType="Button">
        <Setter Property="HorizontalAlignment"
                Value="Stretch" />
        <Setter Property="VerticalAlignment"
                Value="Stretch" />
        <Setter Property="HorizontalContentAlignment"
                Value="Center" />
        <Setter Property="VerticalContentAlignment"
                Value="Center" />
        <Setter Property="SnapsToDevicePixels"
                Value="True" />
        <Setter Property="Padding"
                Value="0" />
        <Setter Property="FontSize"
                Value="10" />
        <Setter Property="FlowDirection"
                Value="RightToLeft" />
        <Setter Property="Background"
                Value="Transparent" />
        <Setter Property="TextElement.Foreground"
                Value="Black" />
        <Setter Property="OverridesDefaultStyle"
                Value="True" />
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="Button">
                    <Border x:Name="Border"
                            CornerRadius="2"
                            BorderThickness="0"
                            Background="{TemplateBinding Background}"
                            BorderBrush="{DynamicResource PersianDateControlsPlus.NormalBorderBrush}">
                        <ContentPresenter Margin="2"
                                          HorizontalAlignment="Center"
                                          VerticalAlignment="Center"
                                          RecognizesAccessKey="True" />
                    </Border>
                    <ControlTemplate.Triggers>

                        <Trigger Property="IsKeyboardFocused"
                                 Value="true">
                            <Setter TargetName="Border"
                                    Property="BorderBrush"
                                    Value="{DynamicResource PersianDateControlsPlus.DefaultedBorderBrush}" />
                        </Trigger>

                        <Trigger Property="IsDefaulted"
                                 Value="true">
                            <Setter TargetName="Border"
                                    Property="BorderBrush"
                                    Value="{DynamicResource PersianDateControlsPlus.DefaultedBorderBrush}" />
                        </Trigger>

                        <Trigger Property="IsPressed"
                                 Value="true">
                            <Setter TargetName="Border"
                                    Property="Background"
                                    Value="{DynamicResource PersianDateControlsPlus.PressedBrush}" />
                            <Setter TargetName="Border"
                                    Property="BorderBrush"
                                    Value="{DynamicResource PersianDateControlsPlus.PressedBorderBrush}" />
                        </Trigger>

                        <Trigger Property="PersianDateControlsPlus:CalendarAssist.IsCurrentDay"
                                 Value="True">
                            <Setter TargetName="Border"
                                    Property="Background"
                                    Value="{DynamicResource PersianDateControlsPlus.CurrentDayBackgroundBrush}" />
                            <Setter TargetName="Border"
                                    Property="TextElement.Foreground"
                                    Value="{DynamicResource PersianDateControlsPlus.CurrentDayForegroundBrush}" />
                        </Trigger>

                        <Trigger Property="PersianDateControlsPlus:CalendarAssist.IsSelectedDate"
                                 Value="True">
                            <Setter TargetName="Border"
                                    Property="Background"
                                    Value="{DynamicResource PersianDateControlsPlus.SelectedDayBackgroundBrush}" />
                        </Trigger>

                        <Trigger Property="PersianDateControlsPlus:CalendarAssist.IsOutOfCurrentMonth"
                                 Value="True">
                            <Setter TargetName="Border"
                                    Property="IsEnabled"
                                    Value="True" />
                            <Setter TargetName="Border"
                                    Property="TextElement.Foreground"
                                    Value="{DynamicResource PersianDateControlsPlus.OutOfCurrenMonthDateForegroundBrush}" />
                            <Setter TargetName="Border"
                                    Property="Background"
                                    Value="{DynamicResource PersianDateControlsPlus.OutOfCurrenMonthDateBackgroundBrush}" />
                        </Trigger>

                        <Trigger Property="PersianDateControlsPlus:CalendarAssist.IsOutOfSpecifiedRange"
                                 Value="True">
                            <Setter TargetName="Border"
                                    Property="IsEnabled"
                                    Value="False" />
                            <Setter TargetName="Border"
                                    Property="TextElement.Foreground"
                                    Value="Transparent" />
                            <Setter TargetName="Border"
                                    Property="Background"
                                    Value="Transparent" />
                        </Trigger>

                        <MultiTrigger>
                            <MultiTrigger.Conditions>
                                <Condition Property="PersianDateControlsPlus:CalendarAssist.IsOutOfSpecifiedRange"
                                           Value="False" />
                                <Condition Property="IsMouseOver"
                                           Value="True" />
                            </MultiTrigger.Conditions>
                            <MultiTrigger.Setters>
                                <Setter TargetName="Border"
                                        Property="TextElement.Foreground"
                                        Value="{DynamicResource PersianDateControlsPlus.SelectedDayMouseOverForegroundBrush}" />
                                <Setter TargetName="Border"
                                        Property="Background"
                                        Value="{DynamicResource PersianDateControlsPlus.SelectedDayMouseOverBackgroundBrush}" />
                            </MultiTrigger.Setters>
                        </MultiTrigger>

                    </ControlTemplate.Triggers>
                </ControlTemplate>
            </Setter.Value>
        </Setter>
        <Setter Property="ContentTemplate">
            <Setter.Value>
                <DataTemplate>
                    <TextBlock x:Name="DateTextBlock"
                               Style="{x:Null}"
                               Text="{Binding}" />
                </DataTemplate>
            </Setter.Value>
        </Setter>
    </Style>
```