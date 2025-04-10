import java.util.List;
import java.util.Map;
import java.util.Scanner;

public class QuestConsoleView {
    private final Scanner scanner;

    public QuestConsoleView() {
        this.scanner = new Scanner(System.in);
    }

    // Display all available quests
    public void displayQuests(List<Quest> quests) {
        System.out.println("\n=== AVAILABLE QUESTS ===");
        for (Quest quest : quests) {
            System.out.printf("[%d] %s - %s (Status: %s)%n",
                    quest.getId(),
                    quest.getTitle(),
                    quest.getDescription(),
                    quest.getStatus());
            System.out.printf("Objectives: %s | Reward: %d XP%n",
                    quest.getObjectives(),
                    quest.getXpReward());
            System.out.println("-----------------------");
        }
    }

    // Display details of a specific quest
    public void displayQuestDetails(Quest quest) {
        System.out.println("\n=== QUEST DETAILS ===");
        System.out.println("Title: " + quest.getTitle());
        System.out.println("Description: " + quest.getDescription());
        System.out.println("Status: " + quest.getStatus());
        System.out.println("Objectives: " + quest.getObjectives());
        System.out.println("XP Reward: " + quest.getXpReward());
        System.out.println("Gold Reward: " + quest.getGoldReward());
        
        if (!quest.getRewardItems().isEmpty()) {
            System.out.println("Item Rewards:");
            for (Item item : quest.getRewardItems()) {
                System.out.println("- " + item.getName());
            }
        }
    }

    // Display quest menu options
    public void displayQuestMenu() {
        System.out.println("\n=== QUEST MENU ===");
        System.out.println("1. View Available Quests");
        System.out.println("2. View Active Quests");
        System.out.println("3. View Completed Quests");
        System.out.println("4. View Quest Details");
        System.out.println("5. Accept Quest");
        System.out.println("6. Complete Quest");
        System.out.println("0. Return to Main Menu");
        System.out.print("Select an option: ");
    }

    // Prompt for quest ID input
    public int promptForQuestId() {
        System.out.print("Enter quest ID: ");
        while (!scanner.hasNextInt()) {
            System.out.println("Invalid input. Please enter a number.");
            scanner.next();
        }
        return scanner.nextInt();
    }

    // Display quest status change
    public void displayQuestStatusChange(int questId, String oldStatus, String newStatus) {
        System.out.printf("Quest %d status changed from %s to %s%n",
                questId, oldStatus, newStatus);
    }

    // Display messages and errors
    public void displayMessage(String message) {
        System.out.println("[INFO] " + message);
    }

    public void displayError(String error) {
        System.out.println("[ERROR] " + error);
    }

    // Helper method to clear screen (platform dependent)
    public void clearScreen() {
        try {
            if (System.getProperty("os.name").contains("Windows")) {
                new ProcessBuilder("cmd", "/c", "cls").inheritIO().start().waitFor();
            } else {
                System.out.print("\033[H\033[2J");
                System.out.flush();
            }
        } catch (Exception e) {
            // Fallback if clearing fails
            System.out.println("\n".repeat(50));
        }
    }
}