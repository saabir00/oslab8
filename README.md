# oslab8
## Code
```
import threading
import time
import random

# Number of waiting chairs in the barber shop
CHAIRS = 3

# Shared state: number of waiting customers (or we can use a list/queue)
waiting_customers = 0

# Lock (mutex) to protect shared state
mutex = threading.Lock()

# Semaphore that counts waiting customers
customers = threading.Semaphore(0)

# Semaphore that signals barber is ready
barber = threading.Semaphore(0)


def barber_thread():
    """
    Barber's behavior:
    - If no customers, barber sleeps (waits on 'customers' semaphore).
    - When a customer arrives, barber wakes up, takes one customer, and cuts hair.
    """
    global waiting_customers

    while True:
        # Wait until at least one customer is available
        customers.acquire()  # Barber sleeps here if no customers

        # Protect shared variable
        with mutex:
            waiting_customers -= 1
            # Barber is ready for one customer now
            barber.release()

        # Simulate haircut time
        haircut_time = random.uniform(1.5, 3.5)
        print(f"[BARBER] Cutting hair... (time = {haircut_time:.2f}s)")
        time.sleep(haircut_time)
        print("[BARBER] Finished haircut.")


def customer_thread(customer_id):
    """
    Customer's behavior:
    - Tries to enter waiting room.
    - If there is a free chair, sits down and waits.
    - If no free chair, leaves the shop.
    """
    global waiting_customers

    with mutex:
        if waiting_customers < CHAIRS:
            waiting_customers += 1
            print(f"[CUSTOMER {customer_id}] Sitting in waiting room. Waiting = {waiting_customers}/{CHAIRS}")

            # Notify barber that a customer is waiting
            customers.release()
        else:
            print(f"[CUSTOMER {customer_id}] No free chair -> leaving.")
            return

    # Wait until barber is ready
    barber.acquire()
    print(f"[CUSTOMER {customer_id}] Getting haircut now.")


def main():
    # Start barber thread (daemon so program can exit when main ends)
    b = threading.Thread(target=barber_thread, daemon=True)
    b.start()

    # Create customers with random arrival times
    customer_id = 1
    total_customers = 12

    for _ in range(total_customers):
        arrival_delay = random.uniform(0.3, 1.2)
        time.sleep(arrival_delay)

        c = threading.Thread(target=customer_thread, args=(customer_id,))
        c.start()
        customer_id += 1

    # Let simulation run a bit
    time.sleep(10)
    print("\n[MAIN] Simulation ended.")


if __name__ == "__main__":
    main()
```
## Answer from terminal:
<img width="1327" height="778" alt="image" src="https://github.com/user-attachments/assets/37dc20a4-13c6-4e45-8063-bc5cbee0ee81" />
