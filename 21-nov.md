~~~c
/************************************************************************/
/* File Name : lc4_memory.c																							*/
/* Purpose   : This file implements the linked_list helper functions		*/
/* 							to manage the LC4 memory																*/
/*																																			*/
/* Author(s) : tjf and you																							*/
/************************************************************************/

#include <stdio.h>
#include "lc4_memory.h"


/*
 * adds a new node to a linked list pointed to by head
 */
int add_to_list (row_of_memory** head,
									short unsigned int address,
									short unsigned int contents)
{

  /* check to see if there is already an entry for this address and update the contents.  no additional steps required in this case */
	row_of_memory* target = search_address(head, address);
	if (target != NULL){
		target->content = contents;
	}
  /* allocate memory for a single node */
	new_node_ptr = malloc(sizeof(row_of_memory));
	new_node_ptr->address = 
	/* populate fields in newly allocated node w/ address&contents, NULL for label and assembly */
	/* do not malloc() storage for label and assembly here - do it in parse_file() and reverse_assemble() */

	/* if *head is NULL, node created is the new head of the list! */

	/* otherwise, insert node into the list in address ascending order */

	/* return 0 for success, -1 if malloc fails */

	return 0 ;
}



/*
 * search linked list by address field, returns node if found
 */
row_of_memory* search_address (row_of_memory* head,
																short unsigned int address)
{
	/* traverse linked list, searching each node for "address"  */

	// while ((head != NULL) && (head->address != address)) {
	// 	head = head -> next;
	// }

	// return head;

	row_of_memory* target = NULL;

	while (head != NULL && head->next != NULL) {
		if (head->address != NULL && head->address == address) {
			target = head;
			break;
		} else {
			head = head->next;
		}
	}
	/* return pointer to node in the list if item is found */
	if (target != NULL) {
		return target;
	} else {
		return NULL ;	
	}
	/* return NULL if list is empty or if "address" isn't found */
}

/*
 * search linked list by opcode field, returns node if found
 */
row_of_memory* search_opcode  (row_of_memory* head,
		                    				short unsigned int opcode)
{
  /* opcode parameter is in the least significant 4 bits of the short int and ranges from 0-15 */
	/* see assignment instructions for a detailed description */
    
  /* traverse linked list until node is found with matching opcode in the most significant 4 bits
	AND "assembly" field of node is NULL */

	/* return pointer to node in the list if item is found */

	/* return NULL if list is empty or if no matching nodes */

	return NULL ;
}

/*
* print the full linked list
*/
void print_list (row_of_memory* head)
{
	/* make sure head isn't NULL */

	/* print out a header */
    
	/* traverse linked list, print contents of each node */

	return ;
}

/*
 * delete entire linked list
 */
int delete_list    (row_of_memory** head )
{
	/* delete entire list node by node */
	/* set the list head pointer to NULL upon deletion */

	return 0 ;
}


/**************************************************************************/
/* File Name : lc4_memory.h																								*/
/* Purpose   : This program contains the structure for the LC4 memory's		*/
/*							linked list and the declarations of the helper functions	*/
/*																																				*/
/* Author(s) : tjf																												*/
/**************************************************************************/

#ifndef LC4_MEMORY_H
#define LC4_MEMORY_H

/*
 * definition of linked list node
 */

typedef struct row_of_memory_struct {
	short unsigned int address ;
	char * label ;
	short unsigned int contents ;
	char * assembly ;
	struct row_of_memory_struct *next ;
} row_of_memory ;


/*
 * declaration of linked list helper functions
 */

int add_to_list (row_of_memory** head,
									short unsigned int address,
									short unsigned int contents) ;

row_of_memory* search_address (row_of_memory* head,
																short unsigned int address) ;

row_of_memory* search_opcode (row_of_memory* head,
															short unsigned int opcode) ;

void print_list (row_of_memory* head ) ;

int delete_list (row_of_memory** head ) ;

#endif



/************************************************************************/
/* File Name : lc4.c																										*/
/* Purpose   : This file contains the main() for this project						*/
/*							main() will call the loader and disassembler functions	*/
/*																																			*/
/* Author(s) : tjf and you																							*/
/************************************************************************/

#include <stdio.h>
#include "lc4_memory.h"
#include "lc4_loader.h"
#include "lc4_disassembler.h"

/* program to mimic pennsim loader and disassemble object files */

int main (int argc, char** argv) {
  
  /* leave plenty of room for the filename */
  char filename[100];
	/*
	 * main() holds the linked list &
	 * only calls functions in other files
	 */

	/* step 1: create head pointer to linked list: memory */
	/* do not change this line - there should no be malloc calls in main() */
	row_of_memory* memory = NULL ;

	short unsigned int address = "0000";
	short unsigned int content = "0000";
	
	add_to_list(memory, address, content);
	print_list(memory);

	// /* step 2: determine filename, then open it	*/
	// /*   TODO: extract filename from argv, pass it to open_file() */
	// // TOCHECK: confirm the action
	// if (argc == 2 && argv[1] != NULL){
	// 	filename = argv[1];
	// }

	// FILE* open_file_result = open_file(file_name);
	// if (open_file_result == NULL) {
	// 	fprintf("error1: usage: ./lc4 <object_file>.obj");
	// 	return 1;
	// }
	// // TODO: check if it's null
	// // error1: usage: ./lc4 <object_file>.obj

	// /* step 3: call function: parse_file() in lc4_loader.c */
	// /*   TODO: call function & check for errors		*/
	// parse_file(filename, memory);


	/* step 4: call function: reverse_assemble() in lc4_disassembler.c */
	/*   TODO: call function & check for errors	*/


	/* step 5: call function: print_list() in lc4_memory.c */
	/*   TODO: call function */


	/* step 6: call function: delete_list() in lc4_memory.c */
	/*   TODO: call function & check for errors	*/


	/* only return 0 if everything works properly */
	return 0 ;
}

~~~