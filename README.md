 import java.util.Scanner;

class ReservationSystem {

    static String storedUserId = "admin";
    static String storedPassword = "1234";

    static String name, trainNo, trainName, classType, date, from, to, pnr = "123456";

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // LOGIN MODULE
        System.out.println("===== LOGIN FORM =====");
        System.out.print("Enter User ID: ");
        String userId = sc.nextLine();

        System.out.print("Enter Password: ");
        String password = sc.nextLine();

        if (userId.equals(storedUserId) && password.equals(storedPassword)) {
            System.out.println("Login Successful!\n");

            int choice;
            do {
                System.out.println("===== ONLINE RESERVATION SYSTEM =====");
                System.out.println("1. Reservation");
                System.out.println("2. Cancellation");
                System.out.println("3. Exit");
                System.out.print("Enter your choice: ");
                choice = sc.nextInt();
                sc.nextLine(); // clear buffer

                switch (choice) {
                    case 1:
                        reservation(sc);
                        break;
                    case 2:
                        cancellation(sc);
                        break;
                    case 3:
                        System.out.println("Thank you!");
                        break;
                    default:
                        System.out.println("Invalid choice!");
                }

            } while (choice != 3);

        } else {
            System.out.println("Invalid Login Credentials!");
        }

        sc.close();
    }

    // RESERVATION MODULE
    static void reservation(Scanner sc) {
        System.out.println("\n===== RESERVATION FORM =====");

        System.out.print("Enter Name: ");
        name = sc.nextLine();

        System.out.print("Enter Train Number: ");
        trainNo = sc.nextLine();

        // Auto-fill train name (simple logic)
        if (trainNo.equals("101")) {
            trainName = "Express";
        } else {
            trainName = "Superfast";
        }

        System.out.println("Train Name: " + trainName);

        System.out.print("Enter Class Type: ");
        classType = sc.nextLine();

        System.out.print("Enter Date of Journey: ");
        date = sc.nextLine();

        System.out.print("From: ");
        from = sc.nextLine();

        System.out.print("To: ");
        to = sc.nextLine();

        System.out.println("\nReservation Successful!");
        System.out.println("PNR Number: " + pnr);
    }

    // CANCELLATION MODULE
    static void cancellation(Scanner sc) {
        System.out.println("\n===== CANCELLATION FORM =====");

        System.out.print("Enter PNR Number: ");
        String inputPnr = sc.nextLine();

        if (inputPnr.equals(pnr)) {
            System.out.println("\nTicket Details:");
            System.out.println("Name: " + name);
            System.out.println("Train No: " + trainNo);
            System.out.println("Train Name: " + trainName);
            System.out.println("From: " + from + " To: " + to);

            System.out.print("Confirm Cancellation? (yes/no): ");
            String confirm = sc.nextLine();

            if (confirm.equalsIgnoreCase("yes")) {
                System.out.println("Ticket Cancelled Successfully!");
            } else {
                System.out.println("Cancellation Aborted!");
            }

        } else {
            System.out.println("Invalid PNR Number!");
        }
    }
}
