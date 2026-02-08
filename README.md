# Student-Management-System
//! Student Management System  (Short Menu).  //? Add Student , //? Show All Students. , /? Check Specific Student. , //? Update Student Data. , //? Delete Student Record. , //? Exit..... 

#include<iostream>
using namespace std;
struct student
{
   string name;
   int rollno;
   int Eng;
   int urdu;
   int math;
   int Total;
   int avg;
};
void add(student st[],int &count)
{
    {
        cout<<"Enter Student name: ";
        cin>>st[count].name;
        cout<<"Student '"<<st[count].name<<"' Rollnumber: ";
        cin>>st[count].rollno;
        cout<<"\nEnter Obtain Marks of 3 Subjects\n";
        cout<<"English: ";
        cin>>st[count].Eng;
        cout<<"Urdu: ";
        cin>>st[count].urdu;
        cout<<"Math: ";
        cin>>st[count].math;
        st[count].Total=st[count].Eng+st[count].math+st[count].urdu;
        st[count].avg=(st[count].Eng+st[count].math+st[count].urdu)/3;
       count++;
       cout<<"student '"<<count<<"' Stored Successfuly!!\n";
    }
    return ;  
}

 void check(student st[], int count, int rollNo)
{
    int found = 0;

    cout << "\n--- Student Details ---\n";

    for (int i = 0; i < count; i++)
    {
        if (st[i].rollno == rollNo)
        {
            cout << "Student index NO: " << i + 1 << endl;
            cout << "Name: " << st[i].name << endl;
            cout << "RollNO: " << st[i].rollno << endl;
            cout << "Marks in English: " << st[i].Eng << endl;
            cout << "Marks in Math: " << st[i].math << endl;
            cout << "Marks in Urdu: " << st[i].urdu << endl;
            cout << "Total Marks = " << st[i].Total << endl;
            cout << "Average = " << st[i].avg << "%" << endl;

            found = 1;
            break;
        }
    }

    if (found!=1)
    {
        cout << "Student Not Found!!" << endl;
    }
}

 void all_data(student st[],int &count)
 {
    for (size_t i = 0; i < count; i++)
    {
              cout<<"Student "<<i+1<<endl;
              cout<<"Name: "<<st[i].name<<endl;
              cout<<"RollNO: "<<st[i].rollno<<endl;
              cout<<"Marks in English: "<<st[i].Eng<<endl;
              cout<<"Marks in Math: "<<st[i].math<<endl;
              cout<<"Marks in Urdu: "<<st[i].urdu<<endl;
              cout<<"Total Marks= "<<st[i].Total<<endl;
              cout<<"Average = "<<st[i].avg<<"%"<<endl;
              cout<<endl;
    }
    return;
 }
 void update (student st[],int &count ,int rollNo)
 {
    int c;
    int  found=0;
   for (size_t i = 0; i < count; i++)
   {
     if (st[i].rollno==rollNo)
     {
        found=1;
       cout<<"Enter choice to update"<<endl;
       cout<<"1. Name\n";
       cout<<"2  Marks\n";
       cout<<"3. Exit\n";
       cin>>c;
       switch (c)
       {
       case 1:
        cout<<"Enter New Name: ";
        cin>>st[i].name;
        cout<<"\n-Name Updated Successfully-\n";
        break;
        break;
        case 3: 
        cout<<"Exit"<<endl;
        break;
        case 2:
        int s;
        cout<<"\n---Which Subject---\n";
        cout<<"1.English\n";
        cout<<"2.Math\n";
        cout<<"3.Urdu\n";
        cout<<"4.All Subjects\n";
        cin>>s;
        switch (s)
        {
        case 1:
           cout<<"\n Enter New Marks (English): ";
           cin>>st[i].Eng;
           cout<<"\n-Marks Updated Successfully-\n";
          break;
        case 2: 
           cout<<"\n Enter New Marks (Math): ";
           cin>>st[i].math;
           cout<<"\n-Marks Updated Successfully-\n";
           break;
        case 3: 
           cout<<"\n Enter New Marks (Urdu): ";
           cin>>st[i].urdu;
           cout<<"\n-Marks Updated Successfully-\n";
           break;
        case 4: 
        {
           cout<<"\n Enter New Marks (English): ";
           cin>>st[i].Eng;
           cout<<"\n Enter New Marks (Math): ";
           cin>>st[i].math;
           cout<<"\n Enter New Marks (Urdu): ";
           cin>>st[i].urdu;
           cout<<"\n-Marks Updated Successfully-\n";
        }
            break;
        default:
        cout<<"Invalid Choice!\n";
          break;
        }
        break;
       
       default:
       cout<<"Invalid Choice!!";
        break;
       }
       st[i].Total = st[i].Eng + st[i].math + st[i].urdu;
        st[i].avg   = st[i].Total / 3;
     }    
   }
   if (found!=1)
   {
     cout << "Student Not Found!!" << endl;
   }
 }
void delet (student st[],int& count ,int rollNo)
{
   int index=-1;
   for (size_t i = 0; i < count; i++)
   {
      if (st[i].rollno==rollNo)
      {
         index=i;
         break;
      }
      return;
   }
   if (index==-1)
   {
      cout<<"\nStudent not found!!";
   }
   for (int j = index; j < count - 1; j++) {
        st[j] = st[j + 1];
    }

    count--; 
    cout << "Student record deleted successfully.\n";
}

int main() {
    system("cls");
   student st[10];
   int count =0;
   int rollNo;
   int n;
do
{
  cout<<"\n{-----MENU-----}\n";
  cout<<"\n1.Add Student\n";
  cout<<"2.Show All Students\n";
  cout<<"3.Check Specific Student Data\n";
  cout<<"4.Update Data\n";
  cout<<"5.Delete Student Record\n";
  cout<<"6.Exit\n";
  cout<<"Enter Your choice: ";
  cin>>n;
  cout<<endl;
  switch (n)
  {
  case 1:
   add(st ,count);
   break;
  case 2: 
  if (count==0)
   {
    cout<<"First add Students Data Then Check Record"<<endl;
   }
  else
  {
   all_data(st ,count);
  }
  break;
  case 3:
  cout<<"Enter Student RollNo: ";
  cin>>rollNo;
  check(st ,count,rollNo); 
  break;
  case 4:
   cout<<"Enter Student RollNo: ";
   cin>>rollNo;
  update(st , count ,rollNo);
  break;
  case 5:
  cout<<"Enter Student RollNo: ";
  cin>>rollNo;
  delet(st,count,rollNo);
  break;
  case 6:
  cout<<"Exiting...."<<endl;
  break;
  default:
  cout<<"?? --Invalid Choice-- ??";
return 0;
  }
} while (n!=6);
cout<<"======================================="<<endl;
cout<<"               Program Ended"<<endl;
cout<<"======================================="<<endl;
return 0;
}
