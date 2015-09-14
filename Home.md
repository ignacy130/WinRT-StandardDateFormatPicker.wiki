#WinRT-StandardDateFormatPicker Wiki

Simple control based on ComboBoxes to pick date in common in Europe and bigger part of the world format dd-mm-yyyy.

##Roadmap
* divide solution to Control and Usage sample +
* add MinYear, MaxYear and MinDay support
* add date ranges support
* create nuget package

##Usage
    <dp:DatePicker x:Name="DatePicker" MinYear="2011" MaxYear="2100" Month="9" MinMonth="1" MaxMonth="8"  Year="200" />
    <TextBlock DataContext="{Binding Date, ElementName=DatePicker}" >
          <Run Text="{Binding Day}"/>/<Run Text="{Binding Month}"/>/<Run Text="{Binding Year}"/>
    </TextBlock>