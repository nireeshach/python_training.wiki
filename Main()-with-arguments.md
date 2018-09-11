simple main function calling:

if __name__ == "__main__":
main()

otherwise if we want to run the main() with the arguments where arguments will give at the runtime.

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    required_args = parser.add_argument_group()
    required_args.add_argument("-i", "--input_file", dest="input_file", required=True)
    required_args.add_argument("-o", "--AML", dest="AML", type=bool, default=False)
    arguments = parser.parse_args()
    main(arguments.input_file, arguments.AML)