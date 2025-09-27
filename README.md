# Exercise 9: Keyboard Automation - Simulate Keystrokes

## Objective
To simulate typing and keyboard shortcuts in a desktop application (Notepad) using UiPath.

---

## Step-by-Step Instructions

### 1. Create a New Project
- Open **UiPath Studio** → New Project → Process.  
- Name it `KeyboardAutomation`.  
- Choose a save location and click **Create**.  

### 2. Open Main Workflow
- After the project is created, `Main.xaml` will open.  
- This is where you will build your workflow.  

### 3. Launch Notepad
- Drag **Start Process** activity into the workflow.  
- Set **FileName** = `C:\Windows\System32\notepad.exe`.  
- This opens Notepad.  

### 4. Simulate Typing
- Drag **Type Into** activity below **Start Process**.  
- Set **Text** = `"Hello, this is automated typing!"`.  
- Use **Indicate on Screen** to select the Notepad window.  

### 5. Simulate Keyboard Shortcut (Save)
- Drag **Send Hotkey** activity below **Type Into**.  
- Set **Key** = `Ctrl+S` (Save shortcut).  
- Indicate the **Save As** dialog.  

### 6. Enter File Name
- Drag another **Type Into** activity.  
- Set **Text** = `"TestFile.txt"`.  
- This will be the filename.  

### 7. Click Save Button
- Drag **Click** activity.  
- Indicate the **Save** button in the dialog.  

### 8. Run the Workflow
- Press **Ctrl+S** to save the workflow.  
- Click **Run** (green play button).  
- UiPath will:
  1. Launch Notepad.  
  2. Type the text.  
  3. Simulate **Ctrl+S**.  
  4. Enter filename.  
  5. Save the file.  

---

## Workflow
1. **Start Process** → Open Notepad  
2. **Type Into** → Enter text  
3. **Send Hotkey** → Save (Ctrl+S)  
4. **Type Into** → File name  
5. **Click** → Save button  

---

## Input
- Text: `"hello world"`  
- File Name: `"TestFile.txt"`  

## Output
- A text file named **TestFile.txt** is created in the chosen location, containing the typed text.  
<img width="1920" height="1200" alt="Screenshot (165)" src="https://github.com/user-attachments/assets/0c5f1eeb-84e8-480a-8fe5-7e5207d4fa19" />
<img width="1920" height="1200" alt="Screenshot (167)" src="https://github.com/user-attachments/assets/c4ebee56-05da-474c-a2fe-8977f7ed6462" />
<img width="736" height="530" alt="image" src="https://github.com/user-attachments/assets/47e099d0-5a04-4bd9-aab2-d524a4f33441" />
<img width="753" height="373" alt="image" src="https://github.com/user-attachments/assets/9176ccec-dc69-4d07-b7cc-bff954fa4ed7" />

---

## Result
Thus, the UiPath workflow successfully simulates keystrokes to type text and save it in Notepad.
