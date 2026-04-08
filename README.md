# Career-summary
Shows total matches, innings, runs, highest score, batting average, strike rate, and 100s/50s.
def safe_average(runs, dismissals):
    """Calculates batting average, avoiding division by zero."""
    if dismissals <= 0:
        return float(runs)
    return runs / dismissals

def career_summary(data):
    # Calculations
    # Average is calculated as Runs / (Innings - Not Outs)
    avg = safe_average(data["runs"], data["innings"] - data["not_outs"])
    strike_rate = (data["runs"] / data["balls_faced"]) * 100
    
    # Print formatted output
    print("-" * 30)
    print("Career Summary")
    print(f"Player: {data['player']}")
    print(f"Matches: {data['matches']}, Innings: {data['innings']}")
    print(f"Runs: {data['runs']}, HS: {data['highest_score']}")
    print(f"Average: {avg:.2f}, Strike Rate: {strike_rate:.2f}")
    print(f"100s/50s: {data['centuries']}/{data['fifties']}")
    print("-" * 30)

# Example dictionary to provide the 'data' argument
player_data = {
    "player": "Example Player",
    "matches": 50,
    "innings": 45,
    "runs": 2100,
    "not_outs": 5,
    "balls_faced": 2350,
    "highest_score": 115,
    "centuries": 3,
    "fifties": 12
}

# This part runs the function when you execute the script
if __name__ == "__main__":
    career_summary(player_data)
