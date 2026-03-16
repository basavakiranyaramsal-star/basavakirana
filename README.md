# basavakirana
atm machine
def withdraw(self):
ask2 = input("please enter your pin")
if ask2 == self.pin:
  amount = int(input("please enter the balance:"))

  if amount>self.balance:
    print("insufficient funds:")
    self.menu()

    else:
      self.balance = self.balance - amount
      print("please collect your cashh", amount, "you are left with ,", self.balance)
      self.menu()

      else:
        print("bhaaaaaaaaaaaaaaaaaaaggg jaaa")
        self.menu()



        def deposit(self):
          ask3 = input("|please enter your pin")
          if ask3 == self>pin:
            amount2 == self.pin:
            amount2 = int("enter the amount to add/deposit."))
            self.balance = self.balance + amount2
            print("your balance has been added,you have," self.balance)
            self.menu()
           else:
              print("bhaaaaaaaaaaaaaaag ja")
              self.menu()
              
              
