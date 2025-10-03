# Sports-Event-Scoreboard
    #include <stdio.h>

    int main() {
    int team1,team2;
    printf("MATCH RESULTS\n");
    printf("Enter TEAM1 score:");
    scanf("%d",&team1);
    printf("Enter TEAM2 score:");
    scanf("%d",&team2);
    if(team1>team2){
      printf("\n🎉Winner:TEAM1!\n");}
      else if(team2>team1){
      printf("\n🎉Winner:TEAM2!\n");}
      else{
      printf("\nIT'S A TIE!");
      }
     //team1 grade
    printf("\nTeam 1 Grade:");
    if(team1>=80){
     printf("GOLD MEDAL🥇");
      printf("\nGrade=A");}
      else if(team1>=60){
      printf("SILVER MEDAL🥈");
      printf("\nGrade=B");}
      else if(team1>=40){
      printf("BRONZE MEDAL🥉");
      printf("\nGrade=C");}
      else{
      printf("\nGrade=D");
    }
    //team2 grade
    printf("\nTeam 2 Grade:");
    if(team2>=80){
    printf("GOLD MEDAL🥇");
      printf("\nGrade=A");}
      else if(team2>=60){
      printf("SILVER MEDAL🥈");
      printf("\nGrade=B");}
      else if(team2>=40){
      printf("BRONZE MEDAL🥉");
      printf("\nGrade=C");}
      else{
      printf("\nGrade=D");
    }
      return 0;
}
