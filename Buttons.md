# MToggleButton

```java
// Create new instance of MToggleButton
MToggleButton button = new MToggleButton("Hello World");
// Add a simple action listener to receive clicks
button.addActionListener(new ActionListener(){
    @Override
    public void on(ActionEvent e){
        System.out.println("Toggled?: " + button.model().isActive());
    }
});
// Add the button to the container
// Assuming that this is a MContainer - (MFrame || MPanel)
this.add(button);
```

# MButton
```java
// Create a new instance of MButton
MButton button = new MButton("Hello World");
// Add a simple action listener to receive clicks
button.addActionListener(new ActionListener(){
    @Override
    public void on(ActionEvent e){
        System.out.println("Toggled?: " + (!e.released));
    }
});
// Add the button to the container
this.add(button);
```