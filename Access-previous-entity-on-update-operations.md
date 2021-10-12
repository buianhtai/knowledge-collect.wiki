1

One simple way is to use an Entity Lifecycle listener to store a reference to the previous state on Entity load and implement a second listener to modify other fields on update.

https://en.wikibooks.org/wiki/Java_Persistence/Advanced_Topics#Events

 `@Entity
 public class SomeEntity{

        @Transient
        private SomeEntity previousState;

        @PostLoad
        private void storeState(){
          previousState = new SomeEntity();
          previousState.setPassword(this.getPassword());  
        }

        @PreUpdate
        private void doBeforeUpdate(){
            if(!previousState.getPassword().equals(this.getPassword()){
                //update time.  
            }
        }
    }`