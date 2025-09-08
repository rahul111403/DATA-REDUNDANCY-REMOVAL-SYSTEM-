# Data Redundancy Removal System

class DataRedundancyRemovalSystem:
    def __init__(self):
        # Using a set for fast duplicate checking
        self.database = set()

    def validate_data(self, data):
        """
        Implement a validation mechanism to ensure data is in correct format.
        For simplicity, let's assume data should be a non-empty string.
        """
        if isinstance(data, str) and data.strip():
            return True
        return False

    def classify_data(self, data):
        """
        Classify data as redundant, false positive, or unique.
        """
        if not self.validate_data(data):
            return "False Positive"
        elif data in self.database:
            return "Redundant"
        else:
            return "Unique"

    def add_data(self, data):
        """
        Add only unique and validated data to the database.
        """
        classification = self.classify_data(data)
        if classification == "Unique":
            self.database.add(data)
            return f"Data '{data}' added successfully."
        else:
            return f"Data '{data}' is {classification}, not added."

    def show_database(self):
        """Display all stored unique entries."""
        return list(self.database)


# Example usage
if __name__ == "__main__":
    system = DataRedundancyRemovalSystem()

    print(system.add_data("User1"))
    print(system.add_data("User2"))
    print(system.add_data(""))  # False positive
    print(system.add_data("User1"))  # Redundant
    print(system.add_data("User3"))

    print("\nFinal Database:", system.show_database())
