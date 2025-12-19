# 🖋️ Blazor WASM WYSIWYG Editor — Pure C# Edition

> **A minimalist, elegant, clean, modern UI and fully C#-driven WYSIWYG editor for Blazor WebAssembly using Bootstrap 5.3 and Google Fonts. No JavaScript or TypeScript required for core logic.**

---

## 🚀 Overview

This is a **pure C#-based WYSIWYG editor** built for **Blazor WebAssembly**. It provides a clean, modern, and minimal UI with elegant Bootstrap 5.3 styling and accent color `#ffdd33`. Designed for developers who want rich text editing **without** relying on JavaScript or TypeScript.

#### Key Features

1. **Basic Text Formatting**

   - Bold: `**bold text**`

   - Italic: `*italic text*`

   - Underline: `__underline text__`

   - Strikethrough: `~~strikethrough text~~`

   - Superscript/Subscript: Use the HTML entities `x²` for superscript and `H₂O` for subscript.

2. **Headings**

   - H1: `# Heading 1`

   - H2: `## Heading 2`

   - H3: `### Heading 3`

   - H4: `#### Heading 4`

   - H5: `##### Heading 5`

   - H6: `###### Heading 6`

3. **Lists**

   - Ordered List:

     ```markdown

     1. First item

     2. Second item

     ```

   - Unordered List:

     ```markdown

     * First item

     * Second item

     ```

   - Task List:

     ```markdown

     - [ ] Task 1

     - [x] Task 2

     ```

   - Nested Lists:

     ```markdown

     1. Parent Item

        1. Sub-item 1

        2. Sub-item 2

     ```

4. **Tables**

   - Table Creation and Editing:

     ```markdown

     | Column 1 | Column 2 |

     | -------- | -------- |

     | Data 1   | Data 2   |

     ```

   - Row and Column Insertion/Deletion: Use the table editing tools provided in the editor.

   - Merging/Splitting Cells: Use the table editing tools provided in the editor.

   - Alignment Options:

     ```markdown

     | Left Align | Center Align | Right Align |

     | :--------- | :---------:| ---------:|

     | Left       |    Center    |      Right  |

     ```

5. **Images**

   - Image Upload:

     ```markdown

     ![Alt Text](path/to/image.jpg)

     ```

   - Image Resizing:

     Use the image editing tools provided in the editor.

   - Image Positioning (Left, Center, Right):

     Use the image editing tools provided in the editor.

   - Captioning:

     ```markdown

     ![Alt Text](path/to/image.jpg "Caption")

     ```

   - Alt Text Editor:

     Use the image properties dialog provided in the editor.

   - Image Linkage:

     ```markdown

     [![Alt Text](path/to/image.jpg)](https://www.example.com)

     ```

6. **Links**

   - URL Insertion:

     ```markdown

     [Link Name](https://www.example.com)

     ```

   - Email Address Insertion:

     ```markdown

     [Email](mailto:example@example.com)

     ```

   - Phone Number Insertion:

     ```markdown

     [Phone](tel:+1234567890)

     ```

   - Link Styling:

     Use the link editing tools provided in the editor.

   - Link Unlink:

     Use the link editing tools provided in the editor.

7. **Media Integration**

   - Video Embedding:

     ```markdown

     <iframe width="560" height="315" src="https://www.youtube.com/embed/dQw4w9WgXcQ" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

     ```

   - Audio Embedding:

     Use the audio editing tools provided in the editor.

   - File Upload and Insertion:

     Use the file upload feature provided in the editor.

   - Multimedia Controls Customization: 

     Use the media control customization options provided in the editor.

8. **Styling and Themes**

   - Theme Selection (Light, Dark):

     Use the theme selection tool provided in the editor.

   - Color Picker for Text:

     Use the color picker tool provided in the editor.

   - Font Styles (Serif, Sans-Serif, Monospace):

     Use the font style options provided in the editor.

9. **Blockquote & Preformatted Text**

   - Blockquote:

     ```markdown

     > This is a blockquote.

     ```

   - Code Block/Preformatted Text:

    ```python

     # Python code

     def hello_world():

         print("Hello, World!")

     ```
     
10. **Code Snippets**

    - Syntax Highlighting:

      Use the code editing tools provided in the editor.

    - Language Selection:

      Specify the language in the code block (e.g., `python`, `javascript`).

    - Live Preview of Code Output:

      Run your code in a separate environment and share the results here.

11. **Undo and Redo**

    - Full Undo/Redo Functionality:

      Use the undo and redo tools provided in the editor.

12. **Accessibility Features**

    - Screen Reader Compatibility:

      Ensure your content is accessible by following web accessibility guidelines.

    - ARIA Attributes for Better Accessibility:

      Add relevant ARIA attributes to improve accessibility for users with disabilities.

    - Keyboard Navigation Support:

      Ensure your content can be navigated using keyboard shortcuts.

13. **Responsive Design Tools**

    - Preview in Different Device Sizes:

      Use responsive design tools provided in the editor.

    - Responsive Image and Media Management:

      Use the responsive media management tools provided in the editor.

14. **Customization Options**

    - Toolbar Customization (Show/Hide, Reorder Buttons):

      Customize the toolbar as per your preference.

    - Additional Plugins or Modules for Special Functions:

      Install and use additional plugins or modules to extend functionality.

15. **Version Control**

    - History Version Tracking:

      Track changes in your content.

    - Rollback to Previous Versions:

      Revert to earlier versions of your content if needed.

16. **Mobile Compatibility**

    - Smooth Performance on Mobile Devices:

      Ensure the editor works seamlessly on mobile devices.

    - Responsive Design:

      Design your content to be responsive for different screen sizes.

17. **Collaboration Features**

    - Real-Time Collaboration (Google Docs-like functionality):

      Collaborate with others in real-time.

    - Commenting and Markup Tools:

      Use commenting and markup tools to discuss and annotate content.

18. **Export Options**

    - Export to HTML, PDF, DOCX, etc.:

      Export your content in different formats for sharing or archiving.

    - Custom Templates for Different Document Formats:

      Create custom templates for various document formats.

19. **Security**

    - Data Encryption:

      Ensure data is encrypted for secure storage and transmission.

    - User Authentication and Permissions:

      Manage user access and permissions securely.

    - Protection Against Cross-Site Scripting (XSS):

      Prevent XSS attacks by sanitizing input and output.

20. **Performance Optimization**

    - Lightweight and Fast-loading Editor:

      Optimize the editor for quick loading times.

    - Efficient Resource Management:

      Manage resources efficiently to ensure smooth operation.

    - Cache Management:

      Implement caching strategies to improve performance.

---

## 📁 Project Structure

```md

WYSIWYG-by-VVG-ONLINE/

├── .github/

│   └── workflows/

│       └── deploy.yml

├── wwwroot/

│   ├── index.html

│   ├── css/

│   │   └── app.scss

│   └── favicon.ico

├── src/

│   ├── BlazorApp.Wasm/

│   │   ├── wwwroot/

│   │   ├── Properties/

│   │   ├── Pages/

│   │   ├── Shared/

│   │   ├── Services/

│   │   ├── _Imports.razor

│   │   ├── App.razor

│   │   ├── Program.cs

│   │   └── index.html

│   └── BlazorApp.Shared/

│       ├── Interfaces/

│       ├── Models/

│       ├── Services/

│       ├── _Imports.razor

│       └── SharedComponents/

├── tests/

│   ├── BlazorApp.Wasm.Tests/

│   │   ├── Pages/

│   │   ├── Shared/

│   │   ├── Services/

│   │   └── TestApp.razor

│   └── BlazorApp.Shared.Tests/

│       ├── Interfaces/

│       ├── Models/

│       ├── Services/

│       ├── _Imports.razor

│       └── SharedComponents/

├── .gitignore

├── WYSIWYG-by-VVG-ONLINE.sln

└── README.md

```

---

## 🎨 Styling & Design

- **Theme**: Elegant, Clean, modern, minimal Bootstrap 5.3 design.

- **Accent Color**: `#ffdd33` (golden yellow) for buttons and highlights.

- **Fonts**:

  - `EB Garamond` for body text — expressive, modern.

  - `IBM Plex Sans` for headers and UI — clean, legible.

  - 'Ubuntu Sans Mono' for code and comments

- **Layout**:

  - Centered editor container.

  - Toolbar above content area.

  - Live HTML preview below.

---

## 🧩 How It Works

### Core Logic (C# Only)

- **ContentModel**: Uses a tree-like structure to represent formatted text. Example

  ```csharp

  public class Bold : ContentElement { public ContentElement Inner { get; } }

  public class PlainText : ContentElement { public string Text { get; } }

  ```

- **HTML Conversion**: Converts content model to HTML using simple escaping.

- **Editor UI**: Blazor components handle rendering and user interaction.

- **No JS**: All editing and formatting logic is in C# — even if we simulate "cursor" or "selection", we use simple model updates.

---

## 🧪 How to Use

**### 1. Prerequisites**

- Visual Studio 2022 or .NET CLI.

- Blazor WebAssembly project `.csproj`.

- Bootstrap 5.3 CSS/JS (included via `_Imports.razor` and `wwwroot`).

- Google Fonts (loaded via CDN in `wwwroot/index.html`).

**### 2. Install Dependencies**

No external libraries needed — **pure C#**.

**### 3. Run the App**

```bash

dotnet run

```

---

## 💡 Features

✅ **Pure C# Core Logic** — No JS/TS required.  

✅ **Bootstrap 5.3 Styling** — Modern, clean, responsive.  

✅ **Live Preview** — HTML output rendered in `<pre>` tag.  

✅ **Minimalist UI** — No clutter, focused on editing experience.  

✅ **No External Libraries** — Built from scratch with Blazor's interop minimalism.

---

## ⚙️ Customization

You can:

- Add more formatting (headers, links, lists) by extending `ContentElement`.

- Add undo/redo stack with C# state management.

- Persist content to local storage or server using Blazor's state management.

---

## 📦 Deployment

This app is ready for deployment to:

- **Azure App Service**

- **GitHub Pages**

- **Any Blazor WASM hosting environment**

Just build and deploy the `wwwroot` and `bin/Release` folders.

---

## 📚 License

Apache License 2.0 — Free to use, code belongs to VVG ONLINE.

---

## 🤝 Contributions

Feel free to fork, submit issues, or suggest improvements. All code is licensed under MIT.

---

## 📞 Contact

For questions or feature requests, open an issue or contact the author.

---

## 🎁 Bonus

You can extend this to support:

- **Export to HTML** (using `HtmlConverter.ToHtml`)

- **Import from HTML**

- **Save/Load** using Blazor's state management

- **Multi-line editing**