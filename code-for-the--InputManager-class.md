import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;
import java.awt.event.MouseAdapter;
import java.awt.event.MouseEvent;
import javax.swing.*;

public class InputManager {
    
    // States for key and mouse inputs
    private boolean[] keys;
    private boolean[] mouseButtons;
    private int mouseX, mouseY;

    public InputManager() {
        keys = new boolean[256];  // Array for tracking key states (256 for all keys)
        mouseButtons = new boolean[3];  // 3 mouse buttons: left, middle, right
        mouseX = mouseY = 0;
    }

    // Initialize input handling
    public void initialize(JFrame frame) {
        // Add KeyListener to track keyboard input
        frame.addKeyListener(new KeyAdapter() {
            @Override
            public void keyPressed(KeyEvent e) {
                keys[e.getKeyCode()] = true;
            }

            @Override
            public void keyReleased(KeyEvent e) {
                keys[e.getKeyCode()] = false;
            }
        });

        // Add MouseListener to track mouse button states
        frame.addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                mouseButtons[e.getButton() - 1] = true;  // Buttons are 1-indexed
            }

            @Override
            public void mouseReleased(MouseEvent e) {
                mouseButtons[e.getButton() - 1] = false;
            }
        });

        // Add MouseMotionListener to track mouse position
        frame.addMouseMotionListener(new MouseAdapter() {
            @Override
            public void mouseMoved(MouseEvent e) {
                mouseX = e.getX();
                mouseY = e.getY();
            }
        });

        // Set the frame to be focusable so it can receive key events
        frame.setFocusable(true);
    }

    // Check if a key is pressed
    public boolean isKeyPressed(int keyCode) {
        return keys[keyCode];
    }

    // Check if a key is released
    public boolean isKeyReleased(int keyCode) {
        return !keys[keyCode];
    }

    // Check if a mouse button is pressed
    public boolean isMouseButtonPressed(int button) {
        return mouseButtons[button];
    }

    // Check if a mouse button is released
    public boolean isMouseButtonReleased(int button) {
        return !mouseButtons[button];
    }

    // Get current mouse position
    public int getMouseX() {
        return mouseX;
    }

    public int getMouseY() {
        return mouseY;
    }

    // Example usage:
    public static void main(String[] args) {
        JFrame frame = new JFrame("Input Manager Example");
        InputManager inputManager = new InputManager();
        inputManager.initialize(frame);

        frame.setSize(800, 600);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setVisible(true);

        // Example loop
        new Timer(16, e -> {
            // Simulate an update loop (about 60 FPS)
            if (inputManager.isKeyPressed(KeyEvent.VK_W)) {
                System.out.println("W key pressed");
            }
            if (inputManager.isMouseButtonPressed(0)) {
                System.out.println("Left mouse button pressed");
            }
            System.out.println("Mouse position: (" + inputManager.getMouseX() + ", " + inputManager.getMouseY() + ")");
        }).start();
    }
}

