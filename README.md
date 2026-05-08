# 🎓 JavaFX & FXML — Complete Course (Beginner → Advanced)

> **How this course works:**
> Each lesson is self-contained. Read the theory, study the examples, do the exercises, then reply `next` to continue to the next lesson. Reply `quiz` at any time to get tested on the current lesson.

---

## 📚 Table of Contents

| # | Module | Topics |
|---|--------|--------|
| 01 | [JavaFX Architecture](#module-01--javafx-architecture) | JVM, toolkit, rendering pipeline |
| 02 | [Your First JavaFX App](#module-02--your-first-javafx-app) | Application class, Stage, Scene |
| 03 | [FXML Fundamentals](#module-03--fxml-fundamentals) | Structure, tags, FXMLLoader |
| 04 | [Controllers](#module-04--controllers) | @FXML, fx:id, initialize() |
| 05 | [Event Handling](#module-05--event-handling) | ActionEvent, MouseEvent, KeyEvent |
| 06 | [Layouts](#module-06--layouts) | VBox, HBox, BorderPane, GridPane, AnchorPane, StackPane |
| 07 | [Controls](#module-07--controls) | Button, Label, TextField, ComboBox, CheckBox, RadioButton, Slider |
| 08 | [CSS Styling](#module-08--css-styling) | Stylesheets, pseudo-classes, custom properties |
| 09 | [Properties & Bindings](#module-09--properties--bindings) | Observable, bind(), bidirectional |
| 10 | [ListView & TableView](#module-10--listview--tableview) | Cell factories, sorting, filtering |
| 11 | [Scene Navigation](#module-11--scene-navigation) | Multi-screen apps, passing data |
| 12 | [Dialogs & Alerts](#module-12--dialogs--alerts) | Alert, Dialog, custom dialogs |
| 13 | [Menus & Toolbars](#module-13--menus--toolbars) | MenuBar, ContextMenu, ToolBar |
| 14 | [Forms & Validation](#module-14--forms--validation) | Input validation, feedback UI |
| 15 | [MVC & MVVM Patterns](#module-15--mvc--mvvm-patterns) | Architecture, separation of concerns |
| 16 | [Custom Components](#module-16--custom-components) | Custom controls, FXML components |
| 17 | [Animations](#module-17--animations) | Transitions, Timeline, KeyFrame |
| 18 | [Multithreading](#module-18--multithreading) | Task, Service, Platform.runLater |
| 19 | [Database Integration](#module-19--database-integration) | SQLite, JDBC, Repository pattern |
| 20 | [Dependency Injection](#module-20--dependency-injection) | Manual DI, CDI basics |
| 21 | [Advanced FXML](#module-21--advanced-fxml) | Dynamic loading, FXMLLoader internals |
| 22 | [Performance & Memory](#module-22--performance--memory) | Virtualization, leak prevention |
| 23 | [Final Project](#module-23--final-project) | Full-stack Task Manager App |

---

## Module 01 — JavaFX Architecture

### 🧠 Theory

JavaFX is a rich client platform for building desktop applications on the JVM. It replaced Swing as the standard Java UI toolkit. Understanding its architecture is essential before writing a single line of UI code.

**The rendering pipeline:**

```
Your Java/FXML Code
        ↓
   Scene Graph          ← tree of Node objects
        ↓
   Prism (renderer)     ← hardware-accelerated via OpenGL / DirectX / Metal
        ↓
   Glass Windowing      ← OS-level window management
        ↓
   Quantum Toolkit      ← bridges Glass + Prism, manages threads
        ↓
   Screen Output
```

**The two critical threads:**
- **JavaFX Application Thread (JAT)** — the only thread allowed to modify the UI. All event handlers, controller code, and Scene Graph mutations run here.
- **Prism Render Thread** — reads the scene graph and renders it. Runs in parallel to JAT. You never touch this directly.

**Scene Graph:**
Every visual element is a `Node`. Nodes form a tree:
```
Stage (window)
  └── Scene (content area)
        └── Root Node (e.g. VBox)
              ├── Label
              ├── TextField
              └── Button
```

### 📐 Key Classes

| Class | Role |
|-------|------|
| `Application` | Entry point, lifecycle hooks |
| `Stage` | The OS window |
| `Scene` | Content holder, attached to Stage |
| `Node` | Base class for all visual elements |
| `Parent` | Node that can have children |
| `Region` | Parent with CSS layout support |
| `Control` | Region with a Skin (skinnable widget) |

### 🔁 Application Lifecycle

```java
// Called on launcher thread
public static void main(String[] args) {
    launch(args); // hands off to JavaFX
}

// Called on JAT — initialize your UI here
@Override
public void start(Stage primaryStage) { ... }

// Optional — called before start()
@Override
public void init() { ... }

// Optional — called when app closes
@Override
public void stop() { ... }
```

### ✅ Practical Example

```java
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.Label;
import javafx.scene.layout.StackPane;
import javafx.stage.Stage;

public class HelloApp extends Application {

    @Override
    public void start(Stage stage) {
        Label label = new Label("Welcome to JavaFX!");
        StackPane root = new StackPane(label);
        Scene scene = new Scene(root, 400, 300);

        stage.setTitle("Hello JavaFX");
        stage.setScene(scene);
        stage.show();
    }

    public static void main(String[] args) {
        launch(args);
    }
}
```

### ⚠️ Common Mistakes

- Modifying UI from a background thread → `IllegalStateException`
- Calling `launch()` more than once → crashes
- Forgetting `stage.show()` → blank window / nothing appears

### 🐛 Debugging Tips

- Enable verbose logging: `-Djavafx.verbose=true` in VM args
- Use `Platform.isFxApplicationThread()` to assert you're on JAT
- Scene Builder preview catches most layout bugs visually

### 🏋️ Exercises

1. Create an app with a Stage titled "My App" showing a label with your name.
2. Override `init()` and print "App initializing..." to console.
3. Override `stop()` and print "App closing...".
4. Change the scene background color to `#1e1e2e` using inline style.

### 🧩 Quiz

> Reply `quiz 01` to get tested on this module.

---

## Module 02 — Your First JavaFX App

### 🧠 Theory

Before touching FXML, you must understand how to build a UI purely in Java. This builds the mental model that FXML simply describes the same objects declaratively.

**Stage properties:**

```java
stage.setTitle("My App");
stage.setWidth(800);
stage.setHeight(600);
stage.setResizable(false);
stage.setMaximized(true);
stage.initStyle(StageStyle.UNDECORATED);  // no title bar
stage.setAlwaysOnTop(true);
stage.centerOnScreen();
```

**Scene:**

```java
Scene scene = new Scene(root);               // auto-size
Scene scene = new Scene(root, 800, 600);     // fixed size
scene.setFill(Color.TRANSPARENT);            // for custom windows
scene.getStylesheets().add("style.css");     // attach CSS
```

**Scene Graph in code:**

```java
VBox root = new VBox(10);          // 10px spacing
root.setPadding(new Insets(20));

Label title = new Label("Dashboard");
title.setStyle("-fx-font-size: 24px; -fx-font-weight: bold;");

Button btn = new Button("Click Me");
btn.setOnAction(e -> System.out.println("Clicked!"));

root.getChildren().addAll(title, btn);
```

### 📦 Project Structure (pure Java app)

```
src/
  main/
    java/
      com/myapp/
        Main.java
        controller/
        model/
        service/
    resources/
      css/
      images/
      fxml/
```

### ✅ Practical Example — Login Screen (pure Java)

```java
public class LoginApp extends Application {

    @Override
    public void start(Stage stage) {
        // Title
        Label titleLabel = new Label("Sign In");
        titleLabel.setStyle("-fx-font-size:28px; -fx-font-weight:bold;");

        // Fields
        TextField emailField = new TextField();
        emailField.setPromptText("Email");
        emailField.setMaxWidth(280);

        PasswordField passField = new PasswordField();
        passField.setPromptText("Password");
        passField.setMaxWidth(280);

        // Button
        Button loginBtn = new Button("Login");
        loginBtn.setPrefWidth(280);
        loginBtn.setOnAction(e -> {
            String email = emailField.getText();
            String pass  = passField.getText();
            System.out.println("Login: " + email);
        });

        // Error label
        Label errorLabel = new Label();
        errorLabel.setStyle("-fx-text-fill: red;");

        // Layout
        VBox form = new VBox(12, titleLabel, emailField, passField, loginBtn, errorLabel);
        form.setAlignment(Pos.CENTER);
        form.setPadding(new Insets(40));

        Scene scene = new Scene(form, 400, 350);
        stage.setTitle("Login");
        stage.setScene(scene);
        stage.show();
    }
}
```

### ⚠️ Common Mistakes

- Not setting `Pos.CENTER` → children align top-left by default
- Forgetting `setMaxWidth` on TextField → stretches full width
- Using `setStyle()` for everything instead of CSS → unmaintainable

### 🏋️ Exercises

1. Build a registration form with: name, email, password, confirm password, and a Register button.
2. Add a "Show password" CheckBox that toggles `PasswordField` ↔ `TextField`.
3. Print all form values to console on submit.

---

## Module 03 — FXML Fundamentals

### 🧠 Theory

FXML is an XML-based markup language for defining JavaFX UI. It separates the **view** (what it looks like) from the **logic** (what it does). This mirrors HTML/CSS/JS separation in web development.

**Why FXML?**
- UI designers can work in Scene Builder without touching Java
- Cleaner, more readable than building UI in Java code
- Hot-reload friendly during development
- Naturally enforces MVC

### 📄 FXML Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>

<!-- 1. Import statements — every JavaFX class used must be imported -->
<?import javafx.scene.layout.VBox?>
<?import javafx.scene.control.Label?>
<?import javafx.scene.control.Button?>

<!-- 2. Root element — the top-level layout node -->
<VBox xmlns:fx="http://javafx.com/fxml"
      fx:controller="com.myapp.controller.MainController"
      spacing="10"
      alignment="CENTER"
      style="-fx-padding: 20;">

    <!-- 3. Child nodes -->
    <Label text="Hello FXML!" style="-fx-font-size: 20px;"/>

    <Button text="Click Me"
            fx:id="myButton"
            onAction="#handleClick"/>

</VBox>
```

**Key FXML namespaces:**
- `xmlns:fx="http://javafx.com/fxml"` — required, enables fx: attributes
- `fx:controller` — links to the Java controller class
- `fx:id` — gives a node an identifier, injected into controller
- `fx:include` — embeds another FXML file
- `fx:define` — declares objects without adding them to the scene
- `fx:factory` — calls a static factory method to create an object
- `fx:value` — sets a value via `valueOf()` static method
- `fx:constant` — references a static constant (e.g. `Integer.MAX_VALUE`)

### 🔌 FXMLLoader

`FXMLLoader` parses the FXML file, instantiates the nodes, and wires up the controller.

```java
// In your Application.start() or wherever you load a screen:
FXMLLoader loader = new FXMLLoader(
    getClass().getResource("/fxml/main.fxml")  // path from resources root
);

Parent root = loader.load();             // parse + instantiate
MainController ctrl = loader.getController();  // get the wired controller

Scene scene = new Scene(root, 800, 600);
stage.setScene(scene);
stage.show();
```

**Resource path rules:**
- Path starts with `/` → absolute from classpath root
- No `/` → relative to the class calling `getResource()`
- Always use `getClass().getResource()` not hardcoded strings

### 🔤 FXML Property Syntax

```xml
<!-- Simple property (matches setter name) -->
<Button text="Submit" prefWidth="200" prefHeight="40"/>

<!-- Nested property (dot notation) -->
<Button>
    <font>
        <Font name="Arial" size="16"/>
    </font>
</Button>

<!-- Static property (from another class) -->
<Button GridPane.rowIndex="0" GridPane.columnIndex="1"/>

<!-- Collection property -->
<VBox>
    <children>
        <Label text="Child 1"/>
        <Label text="Child 2"/>
    </children>
</VBox>

<!-- Default property — VBox's default property is "children", so this is equivalent: -->
<VBox>
    <Label text="Child 1"/>
    <Label text="Child 2"/>
</VBox>
```

### 🔁 FXMLLoader Lifecycle

```
1. FXMLLoader.load() called
2. FXML file parsed (XML parsing)
3. Imports resolved
4. Controller class instantiated (via reflection, no-arg constructor)
5. Nodes instantiated in order
6. fx:id fields injected into controller
7. Event handlers wired (@FXML methods)
8. controller.initialize() called
9. Root node returned to caller
```

### ✅ Practical Example

**`resources/fxml/dashboard.fxml`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.scene.layout.*?>
<?import javafx.scene.control.*?>

<BorderPane xmlns:fx="http://javafx.com/fxml"
            fx:controller="com.myapp.DashboardController"
            prefWidth="900" prefHeight="600">

    <top>
        <HBox style="-fx-background-color: #2d2d2d; -fx-padding: 16;"
              alignment="CENTER_LEFT" spacing="16">
            <Label text="📊 Dashboard"
                   style="-fx-text-fill: white; -fx-font-size: 20px;"/>
        </HBox>
    </top>

    <center>
        <VBox alignment="CENTER" spacing="20" style="-fx-padding: 40;">
            <Label fx:id="welcomeLabel" text="Welcome!"/>
            <Button text="Load Data" onAction="#loadData"/>
        </VBox>
    </center>

    <bottom>
        <Label fx:id="statusLabel" text="Ready"
               style="-fx-padding: 8; -fx-text-fill: grey;"/>
    </bottom>

</BorderPane>
```

**`DashboardController.java`**
```java
public class DashboardController {
    @FXML private Label welcomeLabel;
    @FXML private Label statusLabel;

    @FXML
    public void initialize() {
        welcomeLabel.setText("Welcome, User!");
    }

    @FXML
    private void loadData() {
        statusLabel.setText("Loading...");
    }
}
```

### ⚠️ Common Mistakes

- Wrong resource path → `NullPointerException` on `getResource()`
- Missing `<?import ...?>` → `LoadException: unknown class`
- Forgetting `xmlns:fx` → `fx:id` and `fx:controller` won't work
- Controller has no no-arg constructor → instantiation fails

### 🐛 Debugging Tips

- Wrap `loader.load()` in try-catch and print `e.getCause()` — the real error is usually nested
- Check the exact resource path: `System.out.println(getClass().getResource("/fxml/main.fxml"))`
- Use Scene Builder's "Preview" to catch layout issues visually

### 🏋️ Exercises

1. Convert the Module 02 login form to FXML.
2. Add an `fx:include` for a separate `header.fxml` component.
3. Use `fx:define` to define a `String` resource and reference it in a Label.

---

## Module 04 — Controllers

### 🧠 Theory

The controller is the Java class that handles all logic for an FXML view. It is the **C** in MVC. FXMLLoader instantiates it, injects `fx:id` nodes, and calls `initialize()`.

### `@FXML` Annotation

`@FXML` tells FXMLLoader: "inject this field / call this method from FXML."

```java
public class MyController {

    // Field injection — must match fx:id in FXML exactly
    @FXML private Button submitButton;
    @FXML private TextField nameField;
    @FXML private Label errorLabel;

    // Called automatically after all fx:id fields are injected
    @FXML
    public void initialize() {
        submitButton.setDisable(true);
        nameField.textProperty().addListener((obs, old, val) -> {
            submitButton.setDisable(val.trim().isEmpty());
        });
    }

    // Event handler — referenced in FXML as onAction="#handleSubmit"
    @FXML
    private void handleSubmit(ActionEvent event) {
        String name = nameField.getText();
        errorLabel.setText("Hello, " + name + "!");
    }
}
```

**Rules:**
- `@FXML` fields can be `private`, `protected`, or package-private (not `public`)
- Field name must exactly match `fx:id` value
- `initialize()` has no parameters (or takes no args)
- Event handlers receive the event as parameter OR have no parameter

### 🔗 Accessing the Controller from Outside

```java
FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/main.fxml"));
Parent root = loader.load();
MainController controller = loader.getController();

// Now you can pass data into the controller
controller.setUser(currentUser);
```

### 🔄 Controller Communication

**Parent → Child (pass data in):**
```java
// After loading child FXML:
FXMLLoader loader = new FXMLLoader(...);
Parent child = loader.load();
ChildController ctrl = loader.getController();
ctrl.setData(myData);
```

**Child → Parent (callback):**
```java
// In ChildController:
private Consumer<String> onSave;
public void setOnSave(Consumer<String> callback) { this.onSave = callback; }

// When save happens:
if (onSave != null) onSave.accept(result);

// In ParentController when loading child:
childCtrl.setOnSave(result -> handleChildSave(result));
```

### ✅ Practical Example — Form Controller

```xml
<!-- form.fxml -->
<VBox fx:controller="com.myapp.FormController" spacing="12" style="-fx-padding:24;">
    <TextField fx:id="usernameField" promptText="Username"/>
    <PasswordField fx:id="passwordField" promptText="Password"/>
    <Label fx:id="messageLabel"/>
    <Button text="Submit" onAction="#handleSubmit"/>
</VBox>
```

```java
public class FormController {

    @FXML private TextField usernameField;
    @FXML private PasswordField passwordField;
    @FXML private Label messageLabel;

    @FXML
    public void initialize() {
        // Disable submit until both fields are filled
        BooleanBinding allFilled = usernameField.textProperty().isEmpty()
            .or(passwordField.textProperty().isEmpty());
    }

    @FXML
    private void handleSubmit() {
        String user = usernameField.getText().trim();
        String pass = passwordField.getText();

        if (user.isEmpty() || pass.isEmpty()) {
            showError("All fields required.");
            return;
        }
        showSuccess("Welcome, " + user + "!");
    }

    private void showError(String msg) {
        messageLabel.setText(msg);
        messageLabel.setStyle("-fx-text-fill: #e74c3c;");
    }

    private void showSuccess(String msg) {
        messageLabel.setText(msg);
        messageLabel.setStyle("-fx-text-fill: #2ecc71;");
    }
}
```

### ⚠️ Common Mistakes

- Accessing `@FXML` fields in the constructor → they are `null` at that point
- Naming mismatch between `fx:id` and field name → field stays `null`
- Forgetting `@FXML` on `initialize()` when it needs to be called

### 🏋️ Exercises

1. Create a settings form with 5 fields. In `initialize()`, populate them with default values.
2. Create two controllers (parent + child). Pass a username from parent to child to display.
3. Build a counter: Label showing count, two Buttons (+/-). All wired via FXML + controller.

---

## Module 05 — Event Handling

### 🧠 Theory

JavaFX uses an **event dispatch chain**: events travel down (capture phase) and back up (bubbling phase) the scene graph. You can intercept at any node.

**Common event types:**

| Event Class | Trigger |
|-------------|---------|
| `ActionEvent` | Button click, MenuItem select, Enter in TextField |
| `MouseEvent` | Click, hover, drag |
| `KeyEvent` | Key press/release/type |
| `DragEvent` | Drag-and-drop |
| `ScrollEvent` | Mouse wheel / touchpad |
| `WindowEvent` | Close, focus, show |

### Event Handler Syntax

```java
// 1. Lambda (most common)
button.setOnAction(e -> handleClick());

// 2. Method reference
button.setOnAction(this::handleClick);

// 3. Explicit EventHandler
button.setOnAction(new EventHandler<ActionEvent>() {
    @Override public void handle(ActionEvent e) { handleClick(); }
});

// 4. FXML reference
// onAction="#handleClick"  →  @FXML private void handleClick() { ... }
```

### Mouse Events

```java
node.setOnMouseClicked(e -> {
    System.out.println("Button: " + e.getButton());    // PRIMARY / SECONDARY
    System.out.println("Clicks: " + e.getClickCount()); // double-click = 2
    System.out.println("X: " + e.getX() + " Y: " + e.getY());
});

node.setOnMouseEntered(e -> node.setStyle("-fx-opacity: 0.8;"));
node.setOnMouseExited(e  -> node.setStyle("-fx-opacity: 1.0;"));
```

### Key Events

```java
textField.setOnKeyPressed(e -> {
    if (e.getCode() == KeyCode.ENTER) submitForm();
    if (e.getCode() == KeyCode.ESCAPE) clearForm();
});

scene.setOnKeyPressed(e -> {
    if (e.isControlDown() && e.getCode() == KeyCode.S) saveFile();
});
```

### ✅ Practical Example — Interactive Card

```xml
<VBox fx:id="card" styleClass="card" onMouseEntered="#onHover" onMouseExited="#onLeave">
    <Label text="Hover me!" />
    <Button text="Action" onAction="#onAction"/>
</VBox>
```

```java
@FXML private VBox card;

@FXML private void onHover()  { card.setStyle("-fx-background-color: #e8f4fd;"); }
@FXML private void onLeave()  { card.setStyle(""); }
@FXML private void onAction() { System.out.println("Card action fired"); }
```

### 🏋️ Exercises

1. Build a drawing canvas: on mouse drag, draw dots at cursor position.
2. Add global keyboard shortcuts (Ctrl+N = new, Ctrl+S = save) to a scene.
3. Build a drag-and-drop reorder list between two VBoxes.

---

## Module 06 — Layouts

### 🧠 Theory

Layouts (called **Panes** in JavaFX) control how children are sized and positioned. Choosing the right layout is the most impactful architectural decision for a UI.

### Layout Overview

| Pane | Best For |
|------|---------|
| `VBox` | Vertical stack of items |
| `HBox` | Horizontal row of items |
| `BorderPane` | App shell (top/bottom/left/right/center) |
| `GridPane` | Form layouts, tables |
| `AnchorPane` | Absolute positioning with stretch anchors |
| `StackPane` | Layered/overlapping nodes |
| `FlowPane` | Wrapping row/column of items |
| `TilePane` | Equal-size grid cells |
| `SplitPane` | Resizable split panels |
| `ScrollPane` | Scrollable content area |

### VBox & HBox

```xml
<VBox spacing="10" alignment="CENTER" style="-fx-padding: 16;">
    <Button text="One"/>
    <Button text="Two"/>
    <Button text="Three"/>
</VBox>

<HBox spacing="8" alignment="CENTER_LEFT">
    <Label text="Name:"/>
    <TextField HBox.hgrow="ALWAYS"/>  <!-- stretches to fill remaining space -->
</HBox>
```

### BorderPane (App Shell Pattern)

```xml
<BorderPane>
    <top>    <MenuBar/> </top>
    <left>   <VBox styleClass="sidebar"/> </left>
    <center> <TabPane/> </center>
    <right>  <VBox styleClass="inspector"/> </right>
    <bottom> <StatusBar/> </bottom>
</BorderPane>
```

### GridPane (Forms)

```xml
<GridPane hgap="12" vgap="8" style="-fx-padding: 20;">
    <Label text="First Name:" GridPane.rowIndex="0" GridPane.columnIndex="0"/>
    <TextField GridPane.rowIndex="0" GridPane.columnIndex="1" GridPane.hgrow="ALWAYS"/>

    <Label text="Last Name:"  GridPane.rowIndex="1" GridPane.columnIndex="0"/>
    <TextField GridPane.rowIndex="1" GridPane.columnIndex="1"/>

    <!-- Span across columns -->
    <Button text="Submit"
            GridPane.rowIndex="2" GridPane.columnIndex="0"
            GridPane.columnSpan="2"
            GridPane.halignment="RIGHT"/>
</GridPane>
```

### AnchorPane

```xml
<AnchorPane>
    <!-- Stretches to fill, leaving 60px on the right -->
    <TextArea AnchorPane.topAnchor="0"
              AnchorPane.bottomAnchor="40"
              AnchorPane.leftAnchor="0"
              AnchorPane.rightAnchor="200"/>

    <!-- Fixed-size panel on the right -->
    <VBox AnchorPane.topAnchor="0"
          AnchorPane.bottomAnchor="40"
          AnchorPane.rightAnchor="0"
          prefWidth="200"/>
</AnchorPane>
```

### ✅ Real-World Layout — Settings Page

```xml
<BorderPane>
    <left>
        <VBox spacing="2" styleClass="settings-nav" prefWidth="200">
            <Button text="General"  styleClass="nav-item"/>
            <Button text="Appearance" styleClass="nav-item"/>
            <Button text="Security" styleClass="nav-item"/>
        </VBox>
    </left>
    <center>
        <ScrollPane fitToWidth="true">
            <VBox fx:id="settingsContent" spacing="20" style="-fx-padding: 32;"/>
        </ScrollPane>
    </center>
</BorderPane>
```

### 🏋️ Exercises

1. Build a 3-column dashboard using HBox + VBox nesting.
2. Build a chat UI layout: message list (center) + input bar (bottom) using BorderPane.
3. Build a settings form using GridPane with 6 labeled fields and a Save button spanning 2 columns.

---

## Module 07 — Controls

### 🧠 Theory

Controls are the interactive widgets — the building blocks of every form and dashboard. All extend `Control`, which extends `Region → Parent → Node`.

### Button Family

```xml
<Button text="Primary Action" defaultButton="true"/>
<Button text="Cancel" cancelButton="true"/>
<ToggleButton text="Bold" fx:id="boldBtn"/>

<!-- Grouped toggle (radio-like) -->
<ToggleGroup fx:id="viewGroup"/>
<ToggleButton text="List" toggleGroup="$viewGroup"/>
<ToggleButton text="Grid" toggleGroup="$viewGroup"/>
```

### Text Input

```xml
<TextField promptText="Search..." fx:id="searchField"/>
<PasswordField promptText="Password" fx:id="passField"/>
<TextArea promptText="Write your note..."
          wrapText="true"
          prefRowCount="6"
          fx:id="noteArea"/>
```

### Selection Controls

```xml
<!-- ComboBox -->
<ComboBox fx:id="countryBox" promptText="Select country" prefWidth="200"/>

<!-- ChoiceBox (simpler, no search) -->
<ChoiceBox fx:id="langBox"/>

<!-- CheckBox -->
<CheckBox text="Remember me" fx:id="rememberMe" selected="true"/>

<!-- RadioButton (must be in ToggleGroup) -->
<ToggleGroup fx:id="genderGroup"/>
<RadioButton text="Male"   toggleGroup="$genderGroup"/>
<RadioButton text="Female" toggleGroup="$genderGroup"/>
```

### Range Controls

```xml
<Slider min="0" max="100" value="50" showTickLabels="true" showTickMarks="true"
        fx:id="volumeSlider"/>

<ProgressBar progress="0.6" prefWidth="200"/>
<ProgressIndicator progress="-1"/>  <!-- -1 = indeterminate / spinning -->
```

### Populating a ComboBox in the Controller

```java
@FXML private ComboBox<String> countryBox;

@FXML
public void initialize() {
    countryBox.setItems(FXCollections.observableArrayList(
        "Morocco", "France", "USA", "Germany"
    ));
    countryBox.setValue("Morocco");  // default selection
}
```

### ✅ Practical Example — Profile Form

```xml
<GridPane hgap="12" vgap="10" style="-fx-padding:24;">
    <Label text="Username:"     GridPane.rowIndex="0" GridPane.columnIndex="0"/>
    <TextField fx:id="username" GridPane.rowIndex="0" GridPane.columnIndex="1"/>

    <Label text="Bio:"          GridPane.rowIndex="1" GridPane.columnIndex="0" GridPane.valignment="TOP"/>
    <TextArea fx:id="bio" wrapText="true" prefRowCount="4"
              GridPane.rowIndex="1" GridPane.columnIndex="1"/>

    <Label text="Country:"      GridPane.rowIndex="2" GridPane.columnIndex="0"/>
    <ComboBox fx:id="country"   GridPane.rowIndex="2" GridPane.columnIndex="1"/>

    <CheckBox text="Public profile" fx:id="isPublic"
              GridPane.rowIndex="3" GridPane.columnIndex="1"/>

    <Button text="Save Profile" onAction="#save"
            GridPane.rowIndex="4" GridPane.columnIndex="1"
            GridPane.halignment="RIGHT"/>
</GridPane>
```

### 🏋️ Exercises

1. Build a music player control bar: play/pause ToggleButton, Slider for progress, Label showing time.
2. Build a survey form with 5 questions (mix of RadioButton, CheckBox, TextField, ComboBox).
3. Add real-time character counter below a TextArea (e.g. "142 / 280").

---

## Module 08 — CSS Styling

### 🧠 Theory

JavaFX CSS is similar to web CSS but with different property names (prefixed `-fx-`). Every `Node` can be styled. Styles cascade from parent to child.

### Applying Stylesheets

```java
// In Application.start():
scene.getStylesheets().add(
    getClass().getResource("/css/theme.css").toExternalForm()
);

// In FXML:
// <VBox stylesheets="@../css/theme.css">
```

### Selectors

```css
/* By type */
.button { ... }
.label  { ... }

/* By styleClass (fx:styleClass or styleClass="foo" in FXML) */
.primary-btn { ... }
.card        { ... }

/* By ID (fx:id) */
#submitButton { ... }

/* Pseudo-classes */
.button:hover    { ... }
.button:pressed  { ... }
.button:disabled { ... }
.text-field:focused { ... }

/* Descendant */
.sidebar .button { ... }
```

### Important `-fx-` Properties

```css
.my-button {
    -fx-background-color: #3498db;
    -fx-text-fill: white;
    -fx-font-size: 14px;
    -fx-font-weight: bold;
    -fx-font-family: "Segoe UI";
    -fx-padding: 10 20 10 20;       /* top right bottom left */
    -fx-background-radius: 8;
    -fx-border-color: #2980b9;
    -fx-border-width: 1;
    -fx-border-radius: 8;
    -fx-cursor: hand;
    -fx-effect: dropshadow(gaussian, rgba(0,0,0,0.2), 8, 0, 0, 2);
}

.my-button:hover {
    -fx-background-color: #2980b9;
    -fx-scale-x: 1.02;
    -fx-scale-y: 1.02;
}
```

### Theme Variables (CSS looked-up colors)

```css
/* Define in root */
.root {
    -color-primary:   #3498db;
    -color-secondary: #2ecc71;
    -color-danger:    #e74c3c;
    -color-bg:        #1e1e2e;
    -color-surface:   #2a2a3c;
    -color-text:      #cdd6f4;
}

/* Reference anywhere */
.button { -fx-background-color: -color-primary; }
.label  { -fx-text-fill: -color-text; }
```

### ✅ Practical Example — Dark Theme

```css
/* dark-theme.css */
.root {
    -fx-base: #1e1e2e;
    -fx-background: #1e1e2e;
    -color-primary: #89b4fa;
    -color-surface: #313244;
    -color-text:    #cdd6f4;
    -color-muted:   #6c7086;
    -color-danger:  #f38ba8;
    -color-success: #a6e3a1;
}

.sidebar {
    -fx-background-color: -color-surface;
    -fx-padding: 12;
}

.nav-item {
    -fx-background-color: transparent;
    -fx-text-fill: -color-text;
    -fx-alignment: CENTER_LEFT;
    -fx-padding: 10 16;
    -fx-pref-width: infinity;
    -fx-background-radius: 6;
}

.nav-item:hover   { -fx-background-color: rgba(137,180,250,0.1); }
.nav-item.active  { -fx-background-color: rgba(137,180,250,0.2); -fx-text-fill: -color-primary; }

.card {
    -fx-background-color: -color-surface;
    -fx-background-radius: 12;
    -fx-padding: 20;
    -fx-effect: dropshadow(gaussian, rgba(0,0,0,0.3), 12, 0, 0, 4);
}
```

### 🏋️ Exercises

1. Create a full dark theme stylesheet and apply it to your login form.
2. Style a Button with 4 states: normal, hover, pressed, disabled.
3. Build a CSS-only card component with shadow and hover lift effect.

---

## Module 09 — Properties & Bindings

### 🧠 Theory

JavaFX Properties are observable wrappers around values. They power **data binding** — automatic UI synchronization without manual event wiring.

### Property Types

```java
StringProperty  name     = new SimpleStringProperty("Alice");
IntegerProperty age      = new SimpleIntegerProperty(25);
DoubleProperty  salary   = new SimpleDoubleProperty(50000.0);
BooleanProperty active   = new SimpleBooleanProperty(true);
ObjectProperty<Color> color = new SimpleObjectProperty<>(Color.BLUE);
```

### Listening to Changes

```java
name.addListener((observable, oldValue, newValue) -> {
    System.out.println("Changed from " + oldValue + " to " + newValue);
});
```

### Unidirectional Binding

```java
// label.text always equals name
label.textProperty().bind(name);

// Computed binding
Label fullName = new Label();
fullName.textProperty().bind(
    firstName.concat(" ").concat(lastName)
);

// Number binding
Label display = new Label();
display.textProperty().bind(
    Bindings.format("Age: %d", ageProperty)
);
```

### Bidirectional Binding

```java
// Both stay in sync — change one, the other updates
textField.textProperty().bindBidirectional(nameProperty);
```

### Custom Bindings

```java
// When a is empty, show placeholder
BooleanBinding isEmpty = textField.textProperty().isEmpty();
placeholderLabel.visibleProperty().bind(isEmpty);
submitButton.disableProperty().bind(isEmpty);

// Complex binding
IntegerBinding total = items.sizeProperty().multiply(pricePerItem);
totalLabel.textProperty().bind(Bindings.format("Total: $%.2f", total));
```

### ✅ Practical Example — Live Character Counter

```java
TextArea noteArea = new TextArea();
Label counter = new Label();

IntegerBinding charCount = Bindings.length(noteArea.textProperty());
counter.textProperty().bind(
    Bindings.format("%d / 280", charCount)
);
counter.styleProperty().bind(
    Bindings.when(charCount.greaterThan(280))
        .then("-fx-text-fill: red;")
        .otherwise("-fx-text-fill: gray;")
);
```

### 🏋️ Exercises

1. Bind a Slider value to a Label showing the current number.
2. Bind a ProgressBar to a TextField's length (0..100 chars = 0..1 progress).
3. Build a live password strength meter using a custom `StringBinding`.

---

## Module 10 — ListView & TableView

### 🧠 Theory

These are the two most important data-display controls. Both use **virtual scrolling** — only visible rows are rendered, making them performant with millions of rows.

### ListView

```java
ObservableList<String> items = FXCollections.observableArrayList(
    "Task one", "Task two", "Task three"
);

ListView<String> listView = new ListView<>(items);
listView.getSelectionModel().selectedItemProperty()
    .addListener((obs, old, selected) -> {
        System.out.println("Selected: " + selected);
    });
```

**Custom Cell Factory:**
```java
listView.setCellFactory(lv -> new ListCell<>() {
    @Override
    protected void updateItem(String item, boolean empty) {
        super.updateItem(item, empty);  // ALWAYS call super
        if (empty || item == null) {
            setText(null);
            setGraphic(null);
        } else {
            setText(item);
            setStyle(isSelected() ? "-fx-background-color: #3498db;" : "");
        }
    }
});
```

### TableView

```java
// Model class
public class Task {
    private StringProperty title    = new SimpleStringProperty();
    private StringProperty status   = new SimpleStringProperty();
    private BooleanProperty done    = new SimpleBooleanProperty();
    // getters, setters, property accessors...
}

// In controller:
@FXML private TableView<Task> table;
@FXML private TableColumn<Task, String>  titleCol;
@FXML private TableColumn<Task, String>  statusCol;
@FXML private TableColumn<Task, Boolean> doneCol;

@FXML
public void initialize() {
    titleCol.setCellValueFactory(new PropertyValueFactory<>("title"));
    statusCol.setCellValueFactory(new PropertyValueFactory<>("status"));
    doneCol.setCellValueFactory(new PropertyValueFactory<>("done"));

    table.setItems(taskList);

    // Sorting
    titleCol.setSortType(TableColumn.SortType.ASCENDING);
    table.getSortOrder().add(titleCol);
}
```

**Editable Table:**
```java
table.setEditable(true);
titleCol.setCellFactory(TextFieldTableCell.forTableColumn());
titleCol.setOnEditCommit(e ->
    e.getRowValue().setTitle(e.getNewValue())
);
```

### Filtering

```java
FilteredList<Task> filtered = new FilteredList<>(masterList, t -> true);

searchField.textProperty().addListener((obs, old, val) -> {
    filtered.setPredicate(task ->
        val == null || val.isEmpty() ||
        task.getTitle().toLowerCase().contains(val.toLowerCase())
    );
});

SortedList<Task> sorted = new SortedList<>(filtered);
sorted.comparatorProperty().bind(table.comparatorProperty());
table.setItems(sorted);
```

### 🏋️ Exercises

1. Build a contacts ListView with custom cells showing avatar initials + name + phone.
2. Build a fully sortable + filterable TableView with 4 columns.
3. Add row double-click to open an edit dialog.

---

## Module 11 — Scene Navigation

### 🧠 Theory

Most apps have multiple screens. JavaFX has no built-in router, so you manage navigation yourself. The two main patterns are: **Stage-based** (multiple windows) and **Scene-based** (swap content in one window).

### Pattern 1: Swap the Scene Root (Recommended)

```java
// SceneManager.java — singleton navigator
public class SceneManager {
    private static Stage primaryStage;
    private static final Map<String, Parent> cache = new HashMap<>();

    public static void init(Stage stage) { primaryStage = stage; }

    public static void navigateTo(String fxmlPath) throws IOException {
        if (!cache.containsKey(fxmlPath)) {
            FXMLLoader loader = new FXMLLoader(
                SceneManager.class.getResource(fxmlPath)
            );
            cache.put(fxmlPath, loader.load());
        }
        primaryStage.getScene().setRoot(cache.get(fxmlPath));
    }

    public static <T> T loadWithController(String fxmlPath) throws IOException {
        FXMLLoader loader = new FXMLLoader(
            SceneManager.class.getResource(fxmlPath)
        );
        loader.load();
        return loader.getController();
    }
}
```

### Pattern 2: ContentPane Swap (SPA-style)

```java
// In MainController — swap only the center content
@FXML private AnchorPane contentPane;

public void showView(String fxmlPath) throws IOException {
    Parent view = FXMLLoader.load(getClass().getResource(fxmlPath));
    contentPane.getChildren().setAll(view);
    AnchorPane.setTopAnchor(view, 0.0);
    AnchorPane.setBottomAnchor(view, 0.0);
    AnchorPane.setLeftAnchor(view, 0.0);
    AnchorPane.setRightAnchor(view, 0.0);
}
```

### Passing Data Between Screens

```java
FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/detail.fxml"));
Parent view = loader.load();
DetailController ctrl = loader.getController();
ctrl.setTask(selectedTask);       // push data before showing
contentPane.getChildren().setAll(view);
```

### 🏋️ Exercises

1. Build a 3-screen app (Login → Dashboard → Profile) with back navigation.
2. Pass a user object from LoginController to DashboardController.
3. Add a navigation history stack (back button support).

---

## Module 12 — Dialogs & Alerts

### Alert (Built-in)

```java
// Simple alert
Alert alert = new Alert(Alert.AlertType.INFORMATION);
alert.setTitle("Success");
alert.setHeaderText(null);
alert.setContentText("Task saved successfully!");
alert.showAndWait();

// Confirmation
Alert confirm = new Alert(Alert.AlertType.CONFIRMATION,
    "Delete this task?", ButtonType.YES, ButtonType.NO);
confirm.showAndWait().ifPresent(btn -> {
    if (btn == ButtonType.YES) deleteTask();
});
```

### Custom Dialog

```java
Dialog<Task> dialog = new Dialog<>();
dialog.setTitle("New Task");

// Load FXML into dialog
FXMLLoader loader = new FXMLLoader(getClass().getResource("/fxml/task-form.fxml"));
dialog.getDialogPane().setContent(loader.load());
dialog.getDialogPane().getButtonTypes().addAll(ButtonType.OK, ButtonType.CANCEL);

TaskFormController ctrl = loader.getController();

dialog.setResultConverter(btn -> {
    if (btn == ButtonType.OK) return ctrl.buildTask();
    return null;
});

dialog.showAndWait().ifPresent(task -> saveTask(task));
```

### 🏋️ Exercises

1. Build a "Are you sure?" confirmation before deleting any list item.
2. Build a custom "Add Contact" dialog using FXML that returns a Contact object.
3. Build a non-modal notification toast that auto-hides after 3 seconds.

---

## Module 13 — Menus & Toolbars

```xml
<MenuBar>
    <Menu text="File">
        <MenuItem text="New"  onAction="#newFile"  accelerator="Ctrl+N"/>
        <MenuItem text="Open" onAction="#openFile" accelerator="Ctrl+O"/>
        <SeparatorMenuItem/>
        <MenuItem text="Exit" onAction="#exit"/>
    </Menu>
    <Menu text="Edit">
        <MenuItem text="Undo" accelerator="Ctrl+Z"/>
        <MenuItem text="Redo" accelerator="Ctrl+Y"/>
    </Menu>
</MenuBar>

<ToolBar>
    <Button text="New"  onAction="#newFile"/>
    <Button text="Save" onAction="#save"/>
    <Separator/>
    <ToggleButton text="Bold" fx:id="boldToggle"/>
</ToolBar>
```

**Context menu:**
```java
ContextMenu ctx = new ContextMenu();
MenuItem edit   = new MenuItem("Edit");
MenuItem delete = new MenuItem("Delete");
delete.setOnAction(e -> deleteSelected());
ctx.getItems().addAll(edit, delete);

listView.setContextMenu(ctx);
// or show manually:
node.setOnContextMenuRequested(e -> ctx.show(node, e.getScreenX(), e.getScreenY()));
```

---

## Module 14 — Forms & Validation

### Validation Strategy

```java
public class Validator {

    public static boolean isEmail(String val) {
        return val.matches("^[\\w.]+@[\\w.]+\\.[a-z]{2,}$");
    }

    public static boolean notEmpty(String val) {
        return val != null && !val.trim().isEmpty();
    }

    public static boolean minLength(String val, int min) {
        return val != null && val.length() >= min;
    }
}
```

### Inline Field Validation

```java
private boolean validateField(TextField field, String errorMsg, boolean valid) {
    if (!valid) {
        field.setStyle("-fx-border-color: #e74c3c; -fx-border-radius: 4;");
        // show tooltip or label
    } else {
        field.setStyle("-fx-border-color: #2ecc71; -fx-border-radius: 4;");
    }
    return valid;
}

@FXML
private void handleSubmit() {
    boolean ok = true;
    ok &= validateField(emailField,    "Invalid email",    Validator.isEmail(emailField.getText()));
    ok &= validateField(passwordField, "Min 8 characters", Validator.minLength(passwordField.getText(), 8));
    if (ok) submitForm();
}
```

---

## Module 15 — MVC & MVVM Patterns

### MVC in JavaFX

```
Model      → Plain Java classes (Task, User, Note)
View       → FXML files
Controller → @FXML controller classes
```

### MVVM in JavaFX

```
Model      → Data classes + Repository
ViewModel  → JavaFX Properties + business logic, no UI imports
View       → FXML + Controller that only binds to ViewModel
```

```java
// TaskViewModel.java — no JavaFX UI imports, only javafx.beans
public class TaskViewModel {
    private final StringProperty title    = new SimpleStringProperty();
    private final BooleanProperty done    = new SimpleBooleanProperty();
    private final StringProperty error    = new SimpleStringProperty();

    private final TaskRepository repo;

    public TaskViewModel(TaskRepository repo) {
        this.repo = repo;
    }

    public void save() {
        if (title.get().trim().isEmpty()) {
            error.set("Title is required");
            return;
        }
        repo.save(new Task(title.get()));
        error.set(null);
    }

    // Expose only properties
    public StringProperty titleProperty() { return title; }
    public BooleanProperty doneProperty() { return done; }
    public StringProperty errorProperty() { return error; }
}

// TaskController.java — only binds, no logic
public class TaskController {
    @FXML private TextField titleField;
    @FXML private Label errorLabel;

    private final TaskViewModel vm = new TaskViewModel(new TaskRepositoryImpl());

    @FXML
    public void initialize() {
        titleField.textProperty().bindBidirectional(vm.titleProperty());
        errorLabel.textProperty().bind(vm.errorProperty());
    }

    @FXML
    private void handleSave() { vm.save(); }
}
```

---

## Module 16 — Custom Components

### Custom FXML Component

```java
// TagChip.java
public class TagChip extends HBox {

    @FXML private Label label;
    @FXML private Button removeBtn;

    private final StringProperty tag = new SimpleStringProperty();

    public TagChip() {
        FXMLLoader loader = new FXMLLoader(
            getClass().getResource("/fxml/components/TagChip.fxml")
        );
        loader.setRoot(this);
        loader.setController(this);
        try { loader.load(); }
        catch (IOException e) { throw new RuntimeException(e); }
    }

    @FXML
    public void initialize() {
        label.textProperty().bind(tag);
    }

    public StringProperty tagProperty() { return tag; }
}
```

```xml
<!-- TagChip.fxml -->
<fx:root type="HBox" xmlns:fx="http://javafx.com/fxml"
         styleClass="tag-chip" spacing="4" alignment="CENTER">
    <Label fx:id="label"/>
    <Button fx:id="removeBtn" text="×" styleClass="tag-remove"/>
</fx:root>
```

**Usage in other FXML:**
```xml
<?import com.myapp.components.TagChip?>
<TagChip tag="JavaFX"/>
<TagChip tag="FXML"/>
```

---

## Module 17 — Animations

```java
// Fade transition
FadeTransition fade = new FadeTransition(Duration.millis(300), node);
fade.setFromValue(0);
fade.setToValue(1);
fade.play();

// Translate (slide in from right)
TranslateTransition slide = new TranslateTransition(Duration.millis(250), panel);
slide.setFromX(300);
slide.setToX(0);
slide.play();

// Scale (pop in)
ScaleTransition pop = new ScaleTransition(Duration.millis(200), card);
pop.setFromX(0.8); pop.setFromY(0.8);
pop.setToX(1.0);   pop.setToY(1.0);
pop.setInterpolator(Interpolator.EASE_OUT);
pop.play();

// Sequential
SequentialTransition seq = new SequentialTransition(fade, slide, pop);
seq.play();

// Timeline (custom keyframes)
Timeline pulse = new Timeline(
    new KeyFrame(Duration.ZERO,        new KeyValue(node.opacityProperty(), 1.0)),
    new KeyFrame(Duration.millis(500), new KeyValue(node.opacityProperty(), 0.3)),
    new KeyFrame(Duration.millis(1000),new KeyValue(node.opacityProperty(), 1.0))
);
pulse.setCycleCount(Timeline.INDEFINITE);
pulse.play();
```

---

## Module 18 — Multithreading

### The Rule

> **Only the JavaFX Application Thread (JAT) may touch UI nodes.**
> Long operations must run on a background thread. Results must be dispatched back to JAT.

### Task\<T\>

```java
Task<List<User>> loadTask = new Task<>() {
    @Override
    protected List<User> call() throws Exception {
        updateMessage("Loading users...");        // safe — internally dispatched to JAT
        List<User> users = userRepo.findAll();
        updateProgress(1, 1);
        return users;
    }
};

loadTask.setOnSucceeded(e -> {
    List<User> users = loadTask.getValue();       // on JAT
    tableView.setItems(FXCollections.observableArrayList(users));
    statusLabel.setText("Loaded " + users.size() + " users");
});

loadTask.setOnFailed(e -> {
    Throwable ex = loadTask.getException();
    showError("Failed: " + ex.getMessage());
});

progressBar.progressProperty().bind(loadTask.progressProperty());
statusLabel.textProperty().bind(loadTask.messageProperty());

new Thread(loadTask).start();
// or: Executors.newCachedThreadPool().submit(loadTask);
```

### Platform.runLater (simple one-off dispatch)

```java
new Thread(() -> {
    String result = heavyComputation();
    Platform.runLater(() -> resultLabel.setText(result));  // back to JAT
}).start();
```

---

## Module 19 — Database Integration

### Setup (SQLite + JDBC)

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.45.1.0</version>
</dependency>
```

```java
// DatabaseManager.java
public class DatabaseManager {
    private static final String URL = "jdbc:sqlite:app.db";
    private static Connection connection;

    public static Connection getConnection() throws SQLException {
        if (connection == null || connection.isClosed()) {
            connection = DriverManager.getConnection(URL);
            init();
        }
        return connection;
    }

    private static void init() throws SQLException {
        String sql = """
            CREATE TABLE IF NOT EXISTS tasks (
                id      INTEGER PRIMARY KEY AUTOINCREMENT,
                title   TEXT    NOT NULL,
                status  TEXT    DEFAULT 'TODO',
                done    INTEGER DEFAULT 0
            )
        """;
        connection.createStatement().execute(sql);
    }
}
```

```java
// TaskRepository.java
public class TaskRepositoryImpl implements TaskRepository {

    @Override
    public List<Task> findAll() throws SQLException {
        List<Task> list = new ArrayList<>();
        String sql = "SELECT * FROM tasks ORDER BY id DESC";
        try (ResultSet rs = DatabaseManager.getConnection()
                .createStatement().executeQuery(sql)) {
            while (rs.next()) {
                Task t = new Task();
                t.setId(rs.getInt("id"));
                t.setTitle(rs.getString("title"));
                t.setStatus(rs.getString("status"));
                list.add(t);
            }
        }
        return list;
    }

    @Override
    public void save(Task task) throws SQLException {
        String sql = "INSERT INTO tasks (title, status) VALUES (?, ?)";
        try (PreparedStatement ps = DatabaseManager.getConnection()
                .prepareStatement(sql)) {
            ps.setString(1, task.getTitle());
            ps.setString(2, task.getStatus());
            ps.executeUpdate();
        }
    }
}
```

---

## Module 20 — Dependency Injection

### Manual DI Container

```java
// AppContext.java
public class AppContext {
    private static AppContext instance;
    private final TaskRepository taskRepo;
    private final NoteRepository noteRepo;

    private AppContext() {
        this.taskRepo = new TaskRepositoryImpl();
        this.noteRepo = new NoteRepositoryImpl();
    }

    public static AppContext get() {
        if (instance == null) instance = new AppContext();
        return instance;
    }

    public TaskRepository taskRepo() { return taskRepo; }
    public NoteRepository noteRepo() { return noteRepo; }
}

// In controller:
TaskRepository repo = AppContext.get().taskRepo();
```

### DI with FXMLLoader (controller factory)

```java
loader.setControllerFactory(type -> {
    if (type == TaskController.class)
        return new TaskController(AppContext.get().taskRepo());
    try { return type.getDeclaredConstructor().newInstance(); }
    catch (Exception e) { throw new RuntimeException(e); }
});
```

---

## Module 21 — Advanced FXML

### Dynamic FXML Loading

```java
// Load any FXML and swap it into a container
public void loadView(String fxmlName, Pane container) {
    try {
        FXMLLoader loader = new FXMLLoader(
            getClass().getResource("/fxml/" + fxmlName + ".fxml")
        );
        loader.setControllerFactory(AppContext.get()::getController);
        Node view = loader.load();
        container.getChildren().setAll(view);
    } catch (IOException e) {
        e.printStackTrace();
    }
}
```

### fx:include (Static Embedding)

```xml
<!-- Reuse a sidebar across all screens -->
<BorderPane>
    <left>
        <fx:include source="sidebar.fxml" fx:id="sidebar"/>
    </left>
    <center>
        <fx:include source="content.fxml" fx:id="content"/>
    </center>
</BorderPane>
```

```java
// Access included controller
@FXML private SidebarController sidebarController;  // convention: {fx:id}Controller
```

---

## Module 22 — Performance & Memory

### Key Rules

1. **Use ObservableList mutations** (`add`, `remove`, `set`) instead of replacing the whole list — TableView/ListView re-renders only changed cells.
2. **Reuse cells** — never create new nodes inside `updateItem()` in a cell factory. Create them once in the constructor, update properties only.
3. **Unbind properties** when a controller is discarded to prevent memory leaks.
4. **Use `Task`/`Service`** for all I/O, never block JAT.
5. **Lazy-load FXML** screens only when first navigated to (cache them after).
6. **Avoid deep scene graphs** — flatten where possible, use CSS instead of nested panes for visual effects.

### Memory Leak Prevention

```java
// WRONG — listener holds reference to controller forever
someProperty.addListener((obs, o, n) -> updateUI(n));

// RIGHT — use WeakChangeListener
WeakReference<MyController> ref = new WeakReference<>(this);
ChangeListener<String> listener = (obs, o, n) -> {
    MyController ctrl = ref.get();
    if (ctrl != null) ctrl.updateUI(n);
};
someProperty.addListener(new WeakChangeListener<>(listener));
```

---

## Module 23 — Final Project

### 🏗️ Task Manager — Full Application

**Features:**
- CRUD tasks with title, priority, status, due date, tags
- Filterable + sortable TableView
- Form dialog for create/edit
- SQLite persistence
- Dark theme
- Smooth screen transitions
- Keyboard shortcuts
- Status bar with task count

**Architecture:**
```
com.taskmanager/
  Main.java
  AppContext.java
  model/
    Task.java
    TaskPriority.java (enum)
    TaskStatus.java   (enum)
  repository/
    TaskRepository.java         (interface)
    TaskRepositoryImpl.java
  service/
    TaskService.java
  viewmodel/
    TaskListViewModel.java
    TaskFormViewModel.java
  controller/
    MainController.java
    TaskListController.java
    TaskFormController.java
  components/
    PriorityBadge.java
    StatusBadge.java
  util/
    DateUtil.java
    Validator.java
  resources/
    fxml/
      Main.fxml
      TaskList.fxml
      TaskForm.fxml
      components/PriorityBadge.fxml
    css/
      dark-theme.css
      components.css
    db/
      schema.sql
```

> The full project is built step-by-step across Modules 02–22. By the end you will have applied every concept in this course to a production-quality desktop application.

---

## 📋 Quick Reference

### FXML Attributes Cheatsheet

| Attribute | Purpose |
|-----------|---------|
| `fx:id` | Inject node into controller field |
| `fx:controller` | Specify controller class |
| `fx:include` | Embed another FXML file |
| `fx:define` | Declare object without adding to scene |
| `fx:factory` | Call static factory method |
| `fx:value` | Use `valueOf()` method |
| `onAction` | Wire ActionEvent handler |
| `styleClass` | Assign CSS class |
| `style` | Inline CSS |

### Common Mistakes Quick Reference

| Mistake | Symptom | Fix |
|---------|---------|-----|
| UI change off JAT | `IllegalStateException` | Wrap in `Platform.runLater()` |
| Wrong resource path | `NullPointerException` | Check path starts with `/`, verify resources root |
| Missing `<?import?>` | `LoadException` | Add import for every used class |
| Field name ≠ fx:id | Field is null in initialize | Match names exactly |
| Accessing fields in constructor | NPE | Use `initialize()` instead |
| Not calling `super.updateItem()` | Ghost cells in list | Always call super first |

---

*Reply `next` to begin Module 01 interactively, `quiz N` to test Module N, or `project` to start the final project build.*
