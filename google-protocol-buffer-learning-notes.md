1.C++  
[c++ tutorial](https://developers.google.com/protocol-buffers/docs/cpptutorial)

Sample message:
```
package tutorial;

message Person {
  required string name = 1;
  required int32 id = 2;
  optional string email = 3;

  enum PhoneType {
    MOBILE = 0;
    HOME = 1;
    WORK = 2;
  }

  message PhoneNumber {
    required string number = 1;
    optional PhoneType type = 2 [default = HOME];
  }

  repeated PhoneNumber phone = 4;
}

message AddressBook {
  repeated Person person = 1;
}
```
Generated this message with command:  
     protoc -I=$SRC_DIR --cpp_out=$DST_DIR $SRC_DIR/addressbook.proto  
Using c++ code to access address book using api provided by generated file.  
~~~~c++
	//
	// Created by carl on 11/30/16.
	//
	#include <iostream>
	#include <fstream>
	#include <string>
	#include <algorithm>
	#include "addressbook.pb.h"
	void PromptAddress(tutorial::Person* person) {
		std::cout << "Enter person ID number: ";
		int id;
		std::cin >> id;
		person->set_id(id);
		std::cin.ignore(256, '\n');

		std::cout << "Enter name:";
		std::getline(std::cin, *person->mutable_name());

		std::cout << "Enter email address (blank for none): ";
		std::string email;
		std::getline(std::cin, email);
		if (!email.empty()) {
			person->set_email(email);
		}

		while (true) {
			std::cout << "Enter a phone number (or leave blank to finish): ";
			std::string number;
			std::getline(std::cin, number);
			if (number.empty()) {
				break;
			}

			tutorial::Person::PhoneNumber* phone_number = person->add_phone();
			phone_number->set_number(number);

			std::cout << "Is this a mobile, home, or work phone? ";
			std::string type;
			std::getline(std::cin, type);
			std::transform(type.begin(), type.end(), type.begin(), [](unsigned char c) { return std::toupper(c); });
			if (type == "MOBILE") {
				phone_number->set_type(tutorial::Person::MOBILE);
			} else if (type == "WORK") {
				phone_number->set_type(tutorial::Person::WORK);
			}
			else if (type == "HOME") {
				phone_number->set_type(tutorial::Person::HOME);
			} else {
				std::cout << "Unknow phone type. Using default." << std::endl;
			}
		}
	}

	int main(int argc, char **argv) {
		GOOGLE_PROTOBUF_VERSION;

		tutorial::AddressBook addressBook;
		std::string FilePath = "/home/carl/ClionProjects/cpp_sample2/protoc/addr_book.txt";

		{
			// Reading the existing address book.
			std::fstream input(FilePath, std::ios::in | std::ios::binary);
			if (!input) {
				std::cout << FilePath << "File not found. Creating a new file." << std::endl;
			} else if (!addressBook.ParseFromIstream(&input)) {
				std::cerr << "Failed to parse address book." << std::endl;
				return -1;
			}
		}
		// Add an address
		PromptAddress(addressBook.add_person());

		{
			// Write the new address book back to disk.
			std::fstream output(FilePath, std::ios::out | std::ios::trunc | std::ios::binary);
			if (!addressBook.SerializeToOstream(&output)) {
				std::cerr << "Failed to write address book." << std::endl;
				return -1;
			}
		}
		// Optional: Delete all global objects allocated by libprotobuf.
		google::protobuf::ShutdownProtobufLibrary();
		return 0;
	}
~~~~