// Source code is decompiled from a .class file using FernFlower decompiler.
class stack {
   int[] stck = new int[15];
   int top = -1;

   stack() {
   }

   void push(int var1) {
      if (this.top == 14) {
         System.out.println("stack is full");
      } else {
         this.stck[++this.top] = var1;
      }

   }

   int pop() {
      if (this.top < 0) {
         System.out.println("stack underflow.");
         return 0;
      } else {
         return this.stck[this.top--];
      }
   }

   void display() {
      if (this.top == -1) {
         System.out.println("stack is empty");
      } else {
         System.out.println("stack elements are: ");

         for(int var1 = 0; var1 <= this.top; ++var1) {
            int var10001 = this.stck[var1];
            System.out.print("" + var10001 + ",");
         }
      }

   }
}

