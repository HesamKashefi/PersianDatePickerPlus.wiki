# Customize PersianCalendar
You can customize the appearance of the PersianCalendar in the way that you want.

You just need to provide the needed PARTs of the PersianCalendar in your UI.

For example, add this to your window:

```xaml
<Window ...
        xmlns:PersianDateControlsPlus="clr-namespace:PersianDateControlsPlus;assembly=PersianDateControlsPlus">
    <Window.Resources>
         

    <ControlTemplate TargetType="{x:Type PersianDateControlsPlus:PersianCalendar}"
                     x:Key="PersianDateControlsPlus.PersianCalendarTemplate">
        <Border ClipToBounds="True"
                MinHeight="120"
                MinWidth="120"
                FlowDirection="LeftToRight"
                Margin="1"
                Language="fa">
            <Grid>
                <Grid.RowDefinitions>
                    <RowDefinition Height="Auto" />
                    <RowDefinition />
                    <RowDefinition Height="Auto" />
                </Grid.RowDefinitions>

                <Border Background="#FFEAEEF9"
                        Margin="2">
                    <Grid HorizontalAlignment="Stretch">
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="Auto" />
                            <ColumnDefinition />
                            <ColumnDefinition Width="Auto" />
                        </Grid.ColumnDefinitions>

                        <!-- PART_NextDecadeYearMonthButton (The button for going to the next month/year/decade) -->
                        <Button x:Name="PART_NextDecadeYearMonthButton"
                                Style="{StaticResource PersianDateControlsPlus.CalendarNavigationButtonStyle}"
                                Height="25"
                                Width="23"
                                FontSize="14"
                                TabIndex="0"
                                Grid.Column="0"
                                Margin="8, 0">◄</Button>

                        <!-- PART_TitleButton (the button that shows the current month and navigates to months/years/decades)-->
                        <Button x:Name="PART_TitleButton"
                                Style="{StaticResource PersianDateControlsPlus.CalendarNavigationButtonStyle}"
                                FlowDirection="RightToLeft"
                                Focusable="True"
                                Height="25"
                                FontWeight="Bold"
                                TabIndex="0"
                                Grid.Column="1">خرداد 1376</Button>

                        <!-- PART_PreviousDecadeYearMonthButton (The button for going to the previous month/year/decade) -->
                        <Button x:Name="PART_PreviousDecadeYearMonthButton"
                                Style="{StaticResource PersianDateControlsPlus.CalendarNavigationButtonStyle}"
                                Height="25"
                                Width="23"
                                FontSize="14"
                                TabIndex="0"
                                Grid.Column="2"
                                Margin="8, 0">►</Button>
                    </Grid>
                </Border>

                <!-- PART_GridsHost (The host for month's Days, year months, decades) -->
                <Grid Grid.Row="1"
                      Margin="8"
                      x:Name="PART_GridsHost">
                </Grid>

                <Grid HorizontalAlignment="Stretch"
                      Grid.Row="2">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition />
                        <ColumnDefinition />
                    </Grid.ColumnDefinitions>
                     <!-- PART_ClearDateButton (The button to set the selected date to null) -->
                    <Button x:Name="PART_ClearDateButton"
                            Grid.Column="0"
                            Content="پاک کردن"
                            Style="{StaticResource PersianDateControlsPlus.CalendarNavigationButtonStyle}" />

                     <!-- PART_GoToTodayButton (The button to set the selected date to today) -->
                    <Button x:Name="PART_GoToTodayButton"
                            Grid.Column="1"
                            Content="امروز"
                            Style="{StaticResource PersianDateControlsPlus.CalendarNavigationButtonStyle}" />
                </Grid>

            </Grid>
        </Border>
    </ControlTemplate>

    <Style TargetType="{x:Type PersianDateControlsPlus:PersianCalendar}">
        <Setter Property="Template"
                Value="{StaticResource PersianDateControlsPlus.PersianCalendarTemplate}" />

    </Style>
    </Window.Resources>

    <Grid>
        <PersianDateControlsPlus:PersianCalendar />
    </Grid>
</Window>
```