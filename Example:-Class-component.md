```js
import React from "react";
import { StyleSheet, View } from "react-native";
import DropdownSelect from "react-native-input-select";

export default class App extends React.Component {
  constructor() {
    super();
    this.state = {
      country: "",
    };
  }
  setCountry(country) {
    this.setState({
      country,
    });
  }

  render() {
    return (
      <View style={styles.container}>
        <DropdownSelect
          label="Country"
          placeholder="Select multiple options..."
          options={[
            { name: "Nigeria", code: "NG" },
            { name: "Åland Islands", code: "AX" },
            { name: "Algeria", code: "DZ" },
            { name: "American Samoa", code: "AS" },
            { name: "Andorra", code: "AD" },
            { name: "Angola", code: "AO" },
            { name: "Anguilla", code: "AI" },
            { name: "Antarctica", code: "AQ" },
            { name: "Antigua and Barbuda", code: "AG" },
          ]}
          optionLabel={"name"}
          optionValue={"code"}
          selectedValue={this.state.country}
          onValueChange={(itemValue) => this.setCountry(itemValue)}
          isMultiple
          isSearchable
          primaryColor={"deepskyblue"}
        />
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    alignItems: "center",
    justifyContent: "center",
    backgroundColor: "white",
    paddingHorizontal: 20,
  }
});

```