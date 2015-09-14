#WinRT-StandardDateFormatPicker Wiki

Simple control based on ComboBoxes to pick date in common in Europe and most of the world format dd-mm-yyyy. Now solution contains whole example app - sorry.

##Roadmap
* divide solution to Control and Usage sample +
* add MinYear, MaxYear and MinDay support
* add date ranges support
* create nuget package

##Usage
    <dp:DatePicker x:Name="DatePicker" />
    <TextBlock DataContext="{Binding Date, ElementName=DatePicker}" >
        <Run Text="{Binding Day}"/>/<Run Text="{Binding Month}"/>/<Run Text="{Binding Year}"/>
    </TextBlock>