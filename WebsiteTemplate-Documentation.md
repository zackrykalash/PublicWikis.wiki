# WebsiteTemplate Documentation  

## 📁 Directory Structure  
Create the following structure:  
WebsiteTemplate/
├── Components/
├── Fonts/
├── Images/
├── Pages/
├── Stylesheet/
└── template-model.js


---

## 📄 **File Details**  

### **`template-model.js`**  
- Contains route configurations for template pages.  
- Added to `BundleConfig.cs`:  
  ```csharp
  bundles.Add(new ScriptBundle("~/bundles/08-angulartemplate").Include(
      "~/WebsiteTemplate/template-model.js"
  ));
Included in _Layout.cshtml:

html
@Scripts.Render("~/bundles/08-angulartemplate")
Added 'templateModel' to the appManager module in app.js.

🎨 CSS Configuration
Added to BundleConfig.cs:

csharp
bundles.Add(new StyleBundle("~/Content/03-templatecss").Include(
    "~/WebsiteTemplate/Stylesheet/example.css"
));
Included in _Layout.cshtml:

html
@Styles.Render("~/Content/03-templatecss")
📜 JavaScript Configuration
Added to BundleConfig.cs:

csharp
bundles.Add(new ScriptBundle("~/bundles/02-template").Include(
    // Add relevant JS files here
));
Included in _Layout.cshtml:

html
@Scripts.Render("~/bundles/02-template")

---
