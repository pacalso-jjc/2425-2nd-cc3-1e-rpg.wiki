class QuestListConsoleView:
    """
    A console-based view for displaying a list of quests.
    """
    
    def __init__(self):
        self.quests = []
    
    def display(self, quests):
        """
        Displays the list of quests in the console.
        
        Args:
            quests: List of quest objects to display
        """
        self.quests = quests
        self._clear_screen()
        self._print_header()
        self._print_quest_list()
        self._print_footer()
    
    def _clear_screen(self):
        print("\033c", end="")  # ANSI escape code to clear screen
    
    def _print_header(self):
        print("=" * 50)
        print(" QUEST LIST".center(50))
        print("=" * 50)
        print(f"{'ID':<5} | {'Name':<20} | {'Status':<12} | {'Reward':<10}")
        print("-" * 50)
    
    def _print_quest_list(self):
        if not self.quests:
            print("No quests available.".center(50))
            return
            
        for quest in self.quests:
            print(f"{quest.id:<5} | {quest.name[:18]:<20} | {quest.status:<12} | {quest.reward:<10}")
    
    def _print_footer(self):
        print("=" * 50)
        print(f"Total quests: {len(self.quests)}".center(50))
        print("=" * 50)
    
    def get_user_input(self, prompt="> "):
        """
        Gets input from the user.
        
        Args:
            prompt: The prompt to display
            
        Returns:
            The user's input as a string
        """
        return input(prompt)
    
    def show_message(self, message):
        """
        Displays a message to the user.
        
        Args:
            message: The message to display
        """
        print(message)


# Example usage
if __name__ == "__main__":
    from collections import namedtuple
  
    Quest = namedtuple('Quest', ['id', 'name', 'status', 'reward'])
    
    
    sample_quests = [
        Quest(1, "Slay the Dragon", "Active", "100 Gold"),
        Quest(2, "Rescue the Princess", "Completed", "200 Gold"),
        Quest(3, "Find the Lost Artifact", "Available", "50 Gold"),
        Quest(4, "Defeat the Goblin King", "Failed", "0 Gold"),
    ]
    
   
    view = QuestListConsoleView()
    view.display(sample_quests)
    
    
    user_choice = view.get_user_input("Select a quest ID or Q to quit: ")
    view.show_message(f"You selected: {user_choice}")