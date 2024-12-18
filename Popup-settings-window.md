# Popup Settings Window
In version 1.3+ there is new type of customizable window, called **PopupSettings**. It's designed in similar way to **ModSettings** but unlike ModSettings any values put there are not saved by default. It's designed to act as custom form that user can submit, and it's your job to parse the values and use them however your want.     

##Example
```cs
private void Mod_Settings()
{
    Settings.AddButton("Create Popup Setting", () => { CreatePopupWindow(); });
}

private void CreatePopupWindow()
{
    PopupSetting popupSetting = ModUI.CreatePopupSetting("Some Form", "Submit Form");
    popupSetting.AddText("Print Below text to console");
    popupSetting.AddTextBox("myText", "Some text", string.Empty, "Enter some text...");
    popupSetting.AddSlider("manyTimes", "How many times", 1, 10, 1);
    popupSetting.ShowPopup(MyResult);
}
private void MyResult(string response)
{
    MyParsedResult myParsedResult = ModUI.ParsePopupResponse<MyParsedResult>(response);
    for(int i = 0; i < myParsedResult.manyTimes; i++) 
    {
        ModConsole.Print(response);
    }
}
class MyParsedResult
{
    public string myText;
    public int manyTimes;
}               
```