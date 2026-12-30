# OBSTACLE DETECTION SYSTEM

print("OBSTACLE DETECTION SYSTEM")

distance = int(input("Enter obstacle distance in cm: "))

if distance <= 10:
    print("WARNING! Obstacle detected very close.")
    print("STOP THE VEHICLE!")

elif distance <= 30:
    print("Obstacle detected nearby.")
    print("Slow down the vehicle.")

else:
    print("No nearby obstacle.")
    print("Path is clear.")

print("Detection completed.")
