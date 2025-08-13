import java.util.Scanner;
import java.util.concurrent.TimeUnit;

public class PomodoroTimer {

    public static void main(String[] args) throws InterruptedException {
        Scanner scanner = new Scanner(System.in);

        System.out.println("=== Pomodoro Timer ===");
        System.out.print("Enter work time in minutes: ");
        int workMinutes = scanner.nextInt();

        System.out.print("Enter break time in minutes: ");
        int breakMinutes = scanner.nextInt();

        System.out.println("\nStarting your Pomodoro session...");
        startCountdown(workMinutes, "Work Time");

        System.out.println("\nTime for a break!");
        startCountdown(breakMinutes, "Break Time");

        System.out.println("\n✅ Pomodoro session complete!");
        scanner.close();
    }

    public static void startCountdown(int minutes, String phase) throws InterruptedException {
        int totalSeconds = minutes * 60;

        for (int i = totalSeconds; i > 0; i--) {
            int min = i / 60;
            int sec = i % 60;
            System.out.printf("\r%s - %02d:%02d", phase, min, sec);
            TimeUnit.SECONDS.sleep(1);
        }
        System.out.println();
    }
}
