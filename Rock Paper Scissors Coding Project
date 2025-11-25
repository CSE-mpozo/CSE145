package Project;


/// Matthew Pozo
/// Program simulated a game of Rock, Paper, Scissors game best out of 3, between user and the computer.

import java.util.Scanner;
import java.util.Random;

public class RockPaperScissors {

	public static void main(String[] args) {
		Scanner input = new Scanner(System.in);
		Random random = new Random();
		
		System.out.println("Welcome to Rock Paper Scissors! Best 2 out of 3!");
		
		boolean playAgain = true;
		
		while (playAgain){
			int playerScore = 0; //Tracks players points
			int computerScore = 0; //Tracks computer points
			
			/// Play 3 rounds exactly
			for (int round = 1; round <= 3; round++) {
				System.out.println("\nEnter \"Rock\", \"Paper\", or \"Scissors\":");
				String rawInput = input.nextLine().trim();
				String player = rawInput.toLowerCase();
				String computer = getComputerChoice(random);
				
				///Computer automatically wins the round, if the player's entry is invalid
				if (!isValidChoice(player)) 
				{
					System.out.println("Not a valid input! Computer wins");
					computerScore++;
					
				} else {
					if (player.equals(computer)) {
						System.out.println(capitalize(player) + " v " + capitalize(computer) + "! Tie!");
					} else {
						String roundWinner = decideRoundWinner(player, computer);
						if (roundWinner.equals("player")) {
							System.out.println(capitalize(player) + " v " + capitalize(computer) + "! Player Wins!");
							playerScore++;
							
						} else {
							System.out.println(capitalize(player) + " v " + capitalize(computer) + "! Computer Wins!");
							computerScore++;
						}
					}
				}
				
				System.out.println("Player has won " + playerScore + " times and the computer has won " + computerScore + " times");
			}
			
			/// Figure out and show the overall winner after the 3 rounds
			if (playerScore > computerScore) {
				System.out.println("\nThe Player Wins!");
			} else if (computerScore > playerScore) {
				System.out.println("\nThe Computer Wins!");
			} else {
				System.out.println("\nThe Match is a Tie!");
			}
			
			System.out.println("Play again? \"Yes\" or \"No\"");
			String replayAnswer = input.nextLine().trim();
			if (!replayAnswer.equalsIgnoreCase("Yes")) {
				playAgain = false;
				System.out.println("Goodbye!");
			}
		}
		
		input.close();
	}

	private static String decideRoundWinner(String player, String computer) {
		if (player.equals("rock") && computer.equals("scissors")) return "player";
		if (player.equals("scissors") && computer.equals("paper")) return "player";
		if (player.equals("paper") && computer.equals("rock")) return "player";

		return "computer";
	}

	private static String capitalize(String word) {
		if (word == null || word.isEmpty()) {
			return word;
		}
		return word.substring(0, 1).toUpperCase() + word.substring(1).toLowerCase();
	}

	private static boolean isValidChoice(String player) {
		return player.equals("rock") || player.equals("paper") || player.equals("scissors");
	}

	private static String getComputerChoice(Random random) {
		int pick = random.nextInt(3);
		if (pick == 0) {
			return "rock";
		} else if (pick == 1) {
			return "paper";
		} else {
			return "scissors";
		}
	}

}
