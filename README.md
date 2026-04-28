# How-to-use-TemplateSelector-in-.Net-MAUI-SfAccordion

**Repository Description**  
This repository contains a .NET MAUI sample that demonstrates how to use a `DataTemplateSelector` with the Syncfusion **SfAccordion** control to dynamically apply different templates to accordion items.

The sample shows how to choose between two distinct visual styles for accordion items at runtime based on data conditions, enabling flexible and data‑driven UI customization in .NET MAUI applications.

## Project Overview
The purpose of this project is to help developers understand how to use a custom template selector with the Syncfusion SfAccordion in .NET MAUI. It illustrates how different templates can be applied to accordion items depending on data values, allowing richer and more adaptive user interfaces.

## Features
- Integration of Syncfusion .NET MAUI SfAccordion  
- Use of `DataTemplateSelector` for dynamic template selection  
- Support for multiple item styles within a single accordion  
- Custom header and content layouts using XAML  
- Expand mode configuration to allow a single open item at a time  

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022  
- .NET SDK compatible with .NET MAUI  

## Installation and Running the Project
1. Clone or download this repository to your local machine.
2. Open the solution file in Visual Studio 2022.
3. Restore the NuGet packages by rebuilding the solution.
4. Build and run the project on a supported .NET MAUI platform.

## About Sample

This article illustrates how to use TemplateSelector on [.NET MAUI SfAccordion](https://www.syncfusion.com/maui-controls/maui-accordion). In this example, we will use the TemplateSelector in SfAccordion.

The [SfAccordion](https://help.syncfusion.com/maui/accordion/getting-started) control is properly initialized with the necessary properties. `AccordionTemplateSelector` class is responsible for choosing between two different templates for each item in the accordion There are two styles for the items:
`Custom style` : Has a colored background, a button, and a label for the name.
`Default style` : Just a centered label for the name.
A template selector (AccordionTemplateSelector) decides which style to use for each item. The accordion gets its data from a list called Info in view model, and only one item can be open at a time.

**XAML:**

 ```xml

<ContentPage.BindingContext>
    <local:ItemInfoRepository/>
</ContentPage.BindingContext>

<ContentPage.Resources>
    <ResourceDictionary>
        <local:AccordionTemplateSelector x:Key="accordionTemplateSelector">
            <local:AccordionTemplateSelector.CustomTemplate>
                <DataTemplate>
                    <syncfusion:AccordionItem HeaderBackground="#949cdf">
                        <syncfusion:AccordionItem.Header>
                            <Grid Padding="10,0,0,0">
                                <Grid.ColumnDefinitions>
                                    <ColumnDefinition Width="60"/>
                                    <ColumnDefinition Width="*"/>
                                </Grid.ColumnDefinitions>
                                <Button Text="--" FontAttributes="Bold" CornerRadius="5" BackgroundColor="Transparent" HorizontalOptions="Start" VerticalOptions="CenterAndExpand"/>
                                <Label TextColor="#495F6E" Text="{Binding Name}" Grid.Column="1" VerticalOptions="Center" HorizontalOptions="StartAndExpand" HeightRequest="50" VerticalTextAlignment="Center"/>
                            </Grid>
                        </syncfusion:AccordionItem.Header>
                        <syncfusion:AccordionItem.Content>
                            <Grid BackgroundColor="#e8e8e8" Padding="5,0,0,0">
                                <Label Text="{Binding Description}" VerticalOptions="Center"/>
                            </Grid>
                        </syncfusion:AccordionItem.Content>
                    </syncfusion:AccordionItem>
                </DataTemplate>
            </local:AccordionTemplateSelector.CustomTemplate>
            <local:AccordionTemplateSelector.DefaultTemplate>
                <DataTemplate>
                    <syncfusion:AccordionItem >
                        <syncfusion:AccordionItem.Header>
                            <Grid>
                                <Label TextColor="#495F6E" Text="{Binding Name}" VerticalOptions="Center" HorizontalOptions="Center" HeightRequest="50" VerticalTextAlignment="Center"/>
                            </Grid>
                        </syncfusion:AccordionItem.Header>
                        <syncfusion:AccordionItem.Content>
                            <Grid BackgroundColor="#e8e8e8" Padding="5,0,0,0">
                                <Label Text="{Binding Description}" VerticalOptions="Center"/>
                            </Grid>
                        </syncfusion:AccordionItem.Content>
                    </syncfusion:AccordionItem>
                </DataTemplate>
            </local:AccordionTemplateSelector.DefaultTemplate>
        </local:AccordionTemplateSelector>
    </ResourceDictionary>
</ContentPage.Resources>
<ContentPage.Content>
    <syncfusion:SfAccordion x:Name="accordion" BindableLayout.ItemsSource="{Binding Info}" BindableLayout.ItemTemplateSelector="{StaticResource accordionTemplateSelector}" ExpandMode="SingleOrNone">
    </syncfusion:SfAccordion>
</ContentPage.Content>
 ```
 **ViewModel**
 
 ```csharp

public class AccordionTemplateSelector : DataTemplateSelector
{
    public DataTemplate DefaultTemplate { get; set; }
    public DataTemplate CustomTemplate { get; set; }

    protected override DataTemplate OnSelectTemplate(object item, BindableObject container)
    {
         return (item as ItemInfo).ID % 2 == 0 ? CustomTemplate : DefaultTemplate;
    }
}

public class ItemInfoRepository
{
    public ObservableCollection<ItemInfo> Info { get; set; }

    public ItemInfoRepository()
    {
        Info = new ObservableCollection<ItemInfo>();
        Info.Add(new ItemInfo() { ID = 1, Name = "Cheese burger", Description = "Hamburger accompanied with melted cheese. The term itself is a portmanteau of the words cheese and hamburger. The cheese is usually sliced, then added a short time before the hamburger finishes cooking to allow it to melt." });
        Info.Add(new ItemInfo() { ID = 2, Name = "Veggie burger", Description = "Veggie burger, garden burger, or tofu burger uses a meat analogue, a meat substitute such as tofu, textured vegetable protein, seitan (wheat gluten), Quorn, beans, grains or an assortment of vegetables, which are ground up and formed into patties." });
        Info.Add(new ItemInfo() { ID = 3, Name = "Barbecue burger", Description = "Consists of a hamburger, with the patty topped with chili con carne." });
        Info.Add(new ItemInfo() { ID = 4, Name = "Chili burger", Description = "Prepared with ground beef, mixed with onions and barbecue sauce, and then grilled. Once the meat has been turned once, barbecue sauce is spread on top and grilled until the sauce caramelizes." });
    }
}

public class ItemInfo
{
    public string Name { get; set; }
    public int ID { get; set; }
    public string Description { get; set; }
}

```

 Download the complete sample from [GitHub](https://github.com/SyncfusionExamples/How-to-use-TemplateSelector-in-.Net-MAUI-SfAccordion/tree/TemplateSelector)

## Usage
Run the application to observe how the SfAccordion dynamically applies different templates to items.  
The **custom style** displays a colored background, button, and label, while the **default style** shows a centered label only. The template applied is determined at runtime using the `AccordionTemplateSelector`.

## Documentation
- General Syncfusion documentation:
https://help.syncfusion.com/
- .NET MAUI Introduction:
https://help.syncfusion.com/maui/introduction/overview
- .NET MAUI Accordion Getting Started:
https://help.syncfusion.com/maui/accordion/getting-started

## Additional Resources
- Syncfusion MAUI Accordion product overview:
https://www.syncfusion.com/maui-controls/maui-accordion

## Troubleshooting
- Ensure the template selector is registered in the resource dictionary.
- Verify that ID or condition logic correctly maps to templates.
- Rebuild the solution if UI updates are not reflected.
- Check output logs for binding or rendering errors.

## Support
For detailed API references, template customization guidance, and advanced scenarios, refer to the Syncfusion .NET MAUI Accordion documentation links provided above.