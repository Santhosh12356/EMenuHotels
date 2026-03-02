import java.util.*;

class MenuItem {
    int id;
    String name;
    double price;

    public MenuItem(int id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }
}

class OrderItem {
    MenuItem item;
    int quantity;

    public OrderItem(MenuItem item, int quantity) {
        this.item = item;
        this.quantity = quantity;
    }

    public double getTotal() {
        return item.price * quantity;
    }
}

public class EMenuSystem {

    static List<MenuItem> menu = new ArrayList<>();
    static List<OrderItem> currentOrder = new ArrayList<>();
    static double totalRevenue = 0;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        // Sample Menu
        menu.add(new MenuItem(1, "Cheese Burger", 5.99));
        menu.add(new MenuItem(2, "Veg Pizza", 7.49));
        menu.add(new MenuItem(3, "Fried Rice", 6.25));
        menu.add(new MenuItem(4, "Cold Drink", 1.99));

        int choice;

        do {
            System.out.println("\n=== E-MENU & ONLINE ORDERING SYSTEM ===");
            System.out.println("1. View Menu");
            System.out.println("2. Place Order");
            System.out.println("3. Generate Bill");
            System.out.println("4. Admin Revenue Report");
            System.out.println("5. Exit");
            System.out.print("Enter choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    displayMenu();
                    break;

                case 2:
                    placeOrder(sc);
                    break;

                case 3:
                    generateBill();
                    break;

                case 4:
                    adminReport();
                    break;

                case 5:
                    System.out.println("Thank you for using the system!");
                    break;

                default:
                    System.out.println("Invalid choice!");
            }

        } while (choice != 5);

        sc.close();
    }

    static void displayMenu() {
        System.out.println("\n--- MENU ---");
        for (MenuItem item : menu) {
            System.out.println(item.id + ". " + item.name + " - $" + item.price);
        }
    }

    static void placeOrder(Scanner sc) {
        displayMenu();
        System.out.print("Enter Item ID: ");
        int id = sc.nextInt();

        System.out.print("Enter Quantity: ");
        int qty = sc.nextInt();

        for (MenuItem item : menu) {
            if (item.id == id) {
                currentOrder.add(new OrderItem(item, qty));
                System.out.println("Order Confirmed: " + item.name + " x " + qty);
                return;
            }
        }

        System.out.println("Item not found!");
    }

    static void generateBill() {
        if (currentOrder.isEmpty()) {
            System.out.println("No items ordered!");
            return;
        }

        double total = 0;
        System.out.println("\n--- BILL ---");

        for (OrderItem order : currentOrder) {
            System.out.println(order.item.name + " x " + order.quantity +
                    " = $" + order.getTotal());
            total += order.getTotal();
        }

        System.out.println("Total Amount: $" + total);
        totalRevenue += total;

        currentOrder.clear();
    }

    static void adminReport() {
        System.out.println("\n--- ADMIN DASHBOARD ---");
        System.out.println("Total Revenue: $" + totalRevenue);
    }
}
